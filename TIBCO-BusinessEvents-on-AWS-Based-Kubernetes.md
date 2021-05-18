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

* If you want to use [EFS CSI driver](https://github.com/kubernetes-sigs/aws-efs-csi-driver) to provision PersistenceVolumes, follow [AWS steps](https://docs.aws.amazon.com/eks/latest/userguide/efs-csi.html#efs-create-filesystem)  to create EFS file system

* If you want to use efs-provisioner to provision PersistenceVolumes, follow steps to create [EFS file system](AWS-EFS-file-system)

