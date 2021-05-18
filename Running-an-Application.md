TIBCO BusinessEvents application is deployed using kubernetes yaml file. Please refer to below details.


**Note:** 
* Cloud deployments are supported using RAW yaml files for TIBCO Business Events Application version upto 5.6.1. 


* [Runing an inMemory Application](Running-an-inMemory-Application)
*   [Running an Application without Backing Store ](Running-the-Application-Without-Backing-Store)
*   [Running an Application with Shared Nothing Persistence ](Running-an-Application-with-Shared-Nothing-Store)
*   [Running an Application with Shared All Persistence ](Running-an-Application-with-Shared-All-Storage)

## Syntax for application deployment to kubernetes

* Create Kubernetes objects required for deploying and running the application by using object specification \(`.yaml`\) files.

    **Syntax**:

    ```
    kubectl create -f <kubernetes_object.yaml>
    ```
