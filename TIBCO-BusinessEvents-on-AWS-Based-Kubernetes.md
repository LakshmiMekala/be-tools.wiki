You can run any TIBCO BusinessEvents application on AWS based Kubernetes cluster and monitor them by using TIBCO BusinessEvents Enterprise Administrator Agent. You can also manage business rules through WebStudio by running RMS on AWS based Kubernetes cluster.

* There are options available to create AWS Container platform:

    * [EKS](TIBCO-BusinessEvents-on-Amazon-EKS-Based-Kubernetes-Cluster)
    * [KOPS](Setting-up-a-Kubernetes-Cluster-in-AWS)
    * [Fargate](Setup-AWS-Fargate)


**Note:** Ensure that your application connection properties for database use global variables.

## Setup Amazon RDS for store(backing store) persistence

Create an Amazon RDS based instance and configure it to connect to a TIBCO BusinessEvents supported database \(Oracle, MySQL, DB2, and so on\).

For configuration details, see [Amazon RDS documentation](https://aws.amazon.com/documentation/rds/).    


## Application data persistence

BE Helm chart deployment on aws now supports persistencevolume as dynamic and static Provisioning.

**AWS EKS cluster** supports both static and dynamic Provisioning. In the Helm values.yaml user need to update below values in values.yaml file
* cpType: aws
* pvProvisioningmode: static/dynamic        
    * when set to dynamic,and  storageclass as empty , we will create new storageclass with `<helm-releasename>-be-sc`
    * when set to dynamic, and storageclass: efs-sc, we will assume given storageclass:efs-sc already exists in the cluster.
    * when set to static, storageclass is ignored, as storageclass is not required for static provisioning

**AWS EKS Fargate cluster** supports only static provisioning. In the Helm values.yaml user need to update below values in values.yaml file
* cpType: aws
* pvProvisioningmode: static 
     * when set to static, storageclass is ignored, as storageclass is not required for static provisioning               

Note: User need to create folders inside efs file system for pvProvisioningmode: static as per below fashion
* For logs folder names are- applog, rms-applog, tea-applog
* For store folder names are - store, rms-store
* For rms folder names are - security, notify, webstudio, shared

## Setup EFS file system

* If you want to use [EFS CSI driver](https://github.com/kubernetes-sigs/aws-efs-csi-driver) to provision PersistenceVolumes, follow [AWS steps](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html#efs-create-filesystem)  to create EFS file system

* If you want to use efs-provisioner to provision PersistenceVolumes, follow steps to create [EFS file system](AWS-EFS-file-system)

