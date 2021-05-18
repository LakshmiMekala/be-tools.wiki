You can run any TIBCO BusinessEvents application on Microsoft AWS based Kubernetes cluster and monitor them by using TIBCO BusinessEvents Enterprise Administrator Agent. You can also manage business rules through WebStudio by running RMS on Microsoft AWS based Kubernetes cluster.

* There are options available to create AWS Container platform:

    * [EKS](TIBCO-BusinessEvents-on-Amazon-EKS-Based-Kubernetes-Cluster)
    * [KOPS](Setting-up-a-Kubernetes-Cluster-in-AWS)
    * [Fargate](Setup-AWS-Fargate)


**Note:** Ensure that your application connection properties for database use global variables.

## Setup Amazon RDS for store(backing store) persistence

Create an Amazon RDS based instance and configure it to connect to a TIBCO BusinessEvents supported database \(Oracle, MySQL, DB2, and so on\).

    For configuration details, see [Amazon RDS documentation](https://aws.amazon.com/documentation/rds/).    


## Setup EFS file system

* Create an EFS file system [here](AWS-EFS-file-system)
* If you are using efs csi driver for connection between aws cluster and EFS, refer to efs csi driver page of [Create an Amazon EFS file system](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html#efs-create-filesystem) section and follow the instructions.