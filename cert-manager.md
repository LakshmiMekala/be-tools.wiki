<!-- BusinessEvents applications deployed on cloud platform now supports SSL certificates created from `cncf certificate manager` and `azure key vault certificates` can be pulled and converted to unique keystore.jks and truststore.jks files as required in trustfolder(/opt/tibco/be/certstore) at container runtime before be-engine startup. -->

For BusinessEvents applications configured with ssl,below listed features converts the certificates to unique keystore.jks and truststore.jks before be-engine startup . 

* All Certificates are made available in path `/opt/tibco/be/certstore`

This feature is supported for below listed config providers

* [cmcncf](#cmcncf) Use this if you have certificates created from cncf-cert manager and stored as secrets in kubernetes
* [custom/cmazure](#cmazure) Use this feature, if certificates are created in Azure Key Valut with certificate type as `pem`

### CMCNCF

From the Kubernetes CNCF cert manager- aws and gcp are currently supported

#### Pre-requisites

#### CNCF AWS Setup

* Generate policy with the CA ARN + attach the policy to EKS cluster roles
* Install [cert-manager](https://cert-manager.io/docs/getting-started/) using helm chart / kubectl - into the k8s cluster
* Install CNCF provided [AWS private CA Issuer](https://github.com/cert-manager/aws-privateca-issuer) - into the k8s cluster
* Install CA cluster issuer - by using yaml (CA ARN + Region) - into the k8s cluster
* Create cert using yaml -> o/p: generates cert and stores into a k8s secret

#### CNCF GCP Setup

* Create K8s cluster and enable workload identity
* Create service account and add privateca pools bindings policy to service account
* Bind k8s service account with kubernetes cluster
* Install [cert-manager](https://cert-manager.io/docs/getting-started/) using helm chart / kubectl - into the k8s cluster
* Install CNCF provided [gcp-cas-issuer](https://github.com/jetstack/google-cas-issuer) - into the k8s cluster

### Procedure

* Install CA cluster issuer - by using yaml (projectId + CA pool Id + Region) - into the k8s cluster
* Create cert using yaml -> o/p: generates certificate and stores into a k8s secret
* Add secret created in issue certificate step under certificates section in values.yaml file and deploy BE Helm chart

### Build

To select this provider type, pass `cmcncf` to --config-provider flag while building the BE application image.
Sample:

```sh
./build_image.sh \
-i app \
-s /home/user/tibco/installers \
-a /home/user/tibco/app \
--config-provider cmcncf \
-t fdapp:latest
```

### Run

Following environment variables are applicable for this Config provider type:

* CNCF_KEYSTORE_CERT - Kubernetes secret names required in server keystore(optional), comma seperated values are allowed for multiple certificates
* CNCF_TRUSTSTORE_CERT - Kubernetes secret names required in client truststore(optional), comma seperated values are allowed for multiple certificates

Sample run:

```sh
docker run \
-e "CNCF_KEYSTORE_CERT=http-server-secret" \
-e "CNCF_TRUSTSTORE_CERT=http-client-secret" \
-p 8108:8108 --name=fdapp fdapp:latest
```

### cmazure

* Can find the cmazure in custom folder of config providers

#### Pre-requisites

* Azure account with key vault access
* Create a certificate in keyvault with cert type as pem
* For azure cli, azure service principal credentials

### Build

To select this provider type, pass `cmazure` to --config-provider flag while building the BE application image.
Sample:

```sh
./build_image.sh \
-i app \
-s /home/user/tibco/installers \
-a /home/user/tibco/app \
--config-provider cmazure \
-t fdapp:latest
```

### Run

Following environment variables are applicable for this Config provider type:

* AZ_CLIENT_ID - Azure client id
* AZ_CLIENT_PASSWORD - Azure app password
* AZ_TENANT_ID - Azure tenant id
* AZ_KV_NAME - Azure key vault name
* AZ_KV_KEYSTORE_CERT - Azure keyvault certificate names for server keystore(optional), comma seperated values are allowed for multiple certificates
* AZ_KV_TRUSTSTORE_CERT - Azure keyvault certificate names for client truststore(optional), comma seperated values are allowed for multiple certificates

Sample run:

```sh
docker run \
-e "AZ_CLIENT_ID=<AZ_CLIENT_ID>" \
-e "AZ_CLIENT_PASSWORD=<AZ_CLIENT_PASSWORD>" \
-e "AZ_TENANT_ID=<AZ_TENANT_ID>" \
-e "AZ_KV_NAME=<AZ_KV_NAME>" \
-e "AZ_KV_KEYSTORE_CERT=<AZ_KV_KEYSTORE_CERT>" \
-e "AZ_KV_TRUSTSTORE_CERT=<AZ_KV_TRUSTSTORE_CERT>" \
-p 8108:8108 --name=fdapp fdapp:latest
```
