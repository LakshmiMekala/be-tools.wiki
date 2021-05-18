
Please refer to deployments below.

The following table lists location of sample YAML files for running sample applications and other components:

|Scenario| Sample YAML Files Location|
|--------|------------------------------------------|
|Running TIBCO BusinessEvents application \(FraudDetection\) without cache on cloud_name|cloud\kubernetes\cloud_name\inmemory|
|Running TIBCO BusinessEvents application \(FraudDetectionCache and FraudDetectionStore\) with cache on cloud_name|cloud\kubernetes\cloud_name\cache|
|Running TIBCO BusinessEvents WebStudio on cloud_name|cloud\kubernetes\cloud_name\rms|
|Running TIBCO BusinessEvents Enterprise Administration Agent for monitoring TIBCO BusinessEvents applications on cloud_name|cloud\kubernetes\cloud_name\tea|


**Note**: cloud_name can be AWS, Azure, Openshift, PKS, minikube


* [Running BE Application](Running-an-Application)
* [Running the RMS](Running-on-RMS)
* [ Monitoring TIBCO BusinessEvents Applications](Monitoring-TIBCO-BusinessEvents-Applications)

**Note:** 
* For Openshift cluster deployments, you can use `oc` or `kubectl` cli for deployments to cluster.
## Syntax for application deployment to kubernetes

* Create Kubernetes objects required for deploying and running the application by using object specification \(`.yaml`\) files.

    **Syntax**:

    ```
    kubectl create -f <kubernetes_object.yaml>
    ```
