---
title: "Configuring CI/CD on Kubernetes"
url: /private-mendix-platform/configure-k8s/
description: "Documents the initial configuration for the Private Mendix Platform."
weight: 30
aliases:
    - /private-mendix-platform-configure-k8s/
---
## Introduction

This document explains the configuration options available when configuring a Continuous Integration and Delivery (CI/CD) solution for Private Mendix Platform on a Kubernetes Cluster.

### Prerequisites

To configure the CI/CD pipeline, prepare the following:

* A namespace where you want to deploy the Mendix app.
* An S3-compatible endpoint or Azure storage account where you can store an MDA file.

## Configuring the CI/CD Pipeline

If you have a Kubernetes cluster, you can set Kubernetes as your CI System in **Switch to Admin Mode** > **Settings** > **Build settings** > **Build Utility**. You need to first obtain and configure a [CA certificate](#ca-certificate), and then configure the followings settings:

* [Build Cluster Setting](#build-cluster)
* [Build Images Setting](#build-images)
* [MDA Storage Setting](#mda-storage)

Finally, you must also [register your Kubernetes cluster](#register-cluster).

{{< figure src="/attachments/private-platform/pmp-cicd4.png" class="no-border" >}}

### Obtaining and Configuring the CA Certificate {#ca-certificate}

Most Kubernetes cluster API servers use self-signed certificates. In order to access the API server from Private Mendix Platform, you must add its CA certificate to the operator configuration of the namespace where Private Mendix Platform is installed.

You can obtain the CA certificate by running the following commands:

```text
export context=`kubectl config current-context`
export cluster=`kubectl config view -o jsonpath="{.contexts[?(@.name == \"$context\")].context.cluster}"`
kubectl config view --raw -o jsonpath="{.clusters[?(@.name == \"$cluster\")].cluster.certificate-authority-data}" | base64 -d > custom.crt
```

If you are configuring a custom CA certificate for the first time, you must also update the Mendix Operator configuration for Private Mendix Platform by running the following command:

```text
# update operator configuration
# please switch kubeconfig file if PMP cluster is different with app cluster.
export namespace=YOUR_PMP_NAMESPACE
kubectl -n ${namespace} create secret generic mendix-custom-ca --from-file=custom.crt=custom.crt
echo -e "spec:\n trust:\n    customCASecretName: mendix-custom-ca" > patchfile
kubectl -n ${namespace} patch operatorconfiguration mendix-operator-configuration --type merge --patch-file patchfile
```

If you have already configured a custom CA certificate, you must only add your new CA certificate to the secret and restart Private Mendix Platform.

### Configuring Build Cluster Setting {#build-cluster}

The settings in this section configure the Kubernetes cluster.

* **API Server** – Your Kubernetes API server.
* **Namespace** – The namespace used to create the Kubernetes pod.
* **Token** – You must create a service account, role, and role binding in the above namespace, and then get the service account's token. For reference, see the following shell script:

```text
# create ServiceAccount, Role, and RoleBinding
export NAMESPACE=default
kubectl create namespace $NAMESPACE || true
kubectl apply -f << EOF -
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mxplatform-cicd
  namespace: $NAMESPACE
---
apiVersion: v1
kind: Secret
metadata:
  name: mxplatform-cicd
  namespace: $NAMESPACE
  annotations:
    kubernetes.io/service-account.name: mxplatform-cicd
type: kubernetes.io/service-account-token
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: mxplatform-cicd
  namespace: $NAMESPACE
rules:
- apiGroups:
  - ""
  resources:
  - pods
  - pods/log
  verbs:
  - create
  - get
  - delete
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: mxplatform-cicd
  namespace: $NAMESPACE
subjects:
- kind: ServiceAccount
  name: mxplatform-cicd
  namespace: $NAMESPACE
roleRef:
  kind: Role
  name: mxplatform-cicd
  apiGroup: rbac.authorization.k8s.io
EOF

# get service account token:
kubectl get secret mxplatform-cicd -n$NAMESPACE -o jsonpath='{.data.token}'|base64 -d
# for openshift cluster
kubectl get secret mxplatform-cicd -n$NAMESPACE -o jsonpath='{.metadata.annotations.openshift\.io/token-secret\.value}'
```

### Configuring Build Images Setting {#build-images}

The settings in this section configure the images.

* **Keep Build Pod** – Select this checkbox to keep the build pod after the build is completed. This is useful for troubleshooting if the build failed due to pod creation failure or build failure. You can describe the pod to see its status, or check the logs of the pod.
* **Run As User** – The default value is *1001110000*. For an OpenShift cluster, you must check the user ID range by using the below command, and check the annotations. For example, for `openshift.io/sa.scc.uid-range: 1001190000/10000`, you can choose one ID from the *1001190000 - 1001199999* range.

    ```text
    export NAMESPACE=default
    kubectl get ns $NAMESPACE -oyaml
    ```

* **Build Image** – The default value is `private-cloud.registry.mendix.com/privateplatform/pmp-pipeline-tools`. This image is used to build MDA package and OCI image.
* **Build Package Source** – Select the download source for the *mxbuild* package. The following values are supported:

    * **File Server** – This option allows anonymous access without any authentication.
    * **S3 Bucket** – This option requires an access key ID and secret access key for authentication.
    * **Azure Blob** – This option requires the Azure Workload identity authentication. The default service account is used in the build pod for downloading the *mxbuild* package. To configure the managed identity and service account, perform the following steps:

        1. Create a managed identity in the Azure portal.
        2. Configure federated credentials for the Kubernetes service account.
        3. In the **Managed Identity** section, add a role assignment with the following role:

            * **Storage Blob Data Contributor** – This role permits Private Mendix Platform to read and write MDA blobs (upload deployment packages, read package metadata and SBOM contents). Private Mendix Platform requires the role to upload deployment packages. Read-only access is not sufficient. As a best practice, for increased security, this role should be scoped at the container level, although scoping it to the storage account is also permitted.

        4. Add an annotation to the service account, as in the following example:

            ```text
            kind: ServiceAccount
            metadata:
              name: default
              namespace: default # The same as the one in Configuring Build Cluster Setting
              annotations:
                azure.workload.identity/client-id: {client-id-build}
            ```

* **Build Package Path** – This setting is required for the **File Server** build package source. The default value is `https://cdn.mendix.com/runtime`. If you have your own file server, you must download the package from the Mendix Content Delivery Network, and then upload it to your file server. The file name format is *mxbuild-9.24.1.4658.tar.gz*.
* **S3 Endpoint**, **S3 Bucket Name**, **Region**, **Access Key ID**, **Secret Access Key** – These settings are required for the **S3 Bucket** build package source.
* **Storage Account**, **Container** – These settings are required for the **Azure Blob** build package source.
* **Build OCI Image** – Select this checkbox to build the OCI image besides the MDA file. Only OCI image can be used for deployment if this is checked. This option can be used to avoid configuring anonymous access to your S3 bucket or Azure Blob container.
* **Registry Type** – This setting is only applicable if you selected the **Build OCI Image checkbox.** The following values are supported:

    * **Generic** – Supports user and password authentication
    * **AWS ECR** – Supports IRSA authentication; add the following policy to the IAM role:

        ```text
        {
            "Version": "2012-10-17",
            "Statement": [
                {
                    "Sid": "AllowImageBuilds",
                    "Effect": "Allow",
                    "Action": [
                        "ecr:BatchGetImage",
                        "ecr:BatchCheckLayerAvailability",
                        "ecr:CompleteLayerUpload",
                        "ecr:GetDownloadUrlForLayer",
                        "ecr:InitiateLayerUpload",
                        "ecr:PutImage",
                        "ecr:ListImages",
                        "ecr:UploadLayerPart",
                        "ecr:DescribeRepositories",
                        "ecr:CreateRepository"
                    ],
                    "Resource": "arn:aws:ecr:*:<account_id>:repository/*"
                },
                {
                    "Sid": "AllowAuthentication",
                    "Effect": "Allow",
                    "Action": "ecr:GetAuthorizationToken",
                    "Resource": "*"
                }
            ]
        }
        ```

    * **Azure ACR** – Supports Workload Identity authentication; add the **AcrPush** role to the build managed identity.

* **Runtime Base Image** – This setting is only applicable if you selected the **Build OCI Image** checkbox. The default value is `private-cloud.registry.mendix.com/app-building-blocks`. If you are in an air gap environment, sync tag `ubi9-1-jre{XX}-entrypoint` and `runtime-{YYYYY}`, where `{XX}` is the Java version in your app, and `{YYYYY}` is your app runtime version. For example: `app-building-blocks:ubi9-1-jre21-entrypoint` and `app-building-blocks:runtime-10.12.1.39914`.
* **Allow Anonymous Access** – Select this checkbox if above Runtime Base Image is accessible without authentication.
* **Runtime Base Registry User** – This setting is only applicable if you did not select the **Allow Anonymous Access** checkbox. User name for the registry authentication.
* **Runtime Base Registry Password** – This setting is only applicable if you did not select the **Allow Anonymous Access** checkbox. Password for the registry authentication.
* **OCI Registry** – This setting is only applicable if you selected the **Build OCI Image** checkbox. This registry is used to store OCI image, also repository name should be appended to the registry, quay.io/pmp as an example. 
* **OCI Registry User** – This setting is only applicable if you selected the **Build OCI Image** checkbox. User name for the registry authentication.
* **OCI Registry Password** – This setting is only applicable if you selected the **Build OCI Image** checkbox. Password for the registry authentication.

### Configuring MDA Storage Setting {#mda-storage}

The settings in this section configure the storage for build output artifacts.

* **Mda Storage Option** – Configure where to store the build output artifacts. The supported values are S3 Bucket and Azure Blob. This option requires the Azure Workload identity authentication. The default service account is used in the build pod for uploading the build artifacts. To configure the managed identity and service account, perform the following steps:

    1. Create or reuse a Managed Identity on Azure portal, and configure federated credentials for the Kubernetes service account. This identity will be used as the Private Mendix Platform Managed Identity (PMP-MI).
    2. In the **Managed Identity**, add a role assignment with the following role:

        * **Storage Blob Data Contributor** – This role permits Private Mendix Platform to read and write MDA blobs (upload deployment packages, read package metadata and SBOM contents). Private Mendix Platform requires the role to upload deployment packages. Read-only access is not sufficient. As a best practice, for increased security, this role should be scoped at the container level, although scoping it to the storage account is also permitted.

    3. Optional: Add annotations for the build pod and Private Mendix Platform to the service account, as in the following example:

        ```text
        kind: ServiceAccount
        metadata:
            name: {pmp-serviceaccount-name}
            namespace: {pmp-namespace} # The namespace where Private Mendix Platform is installed
            annotations:
                azure.workload.identity/client-id: {client-id-pmp}
        ```

        This step is not required when a storage plan already annotates the ServiceAccount, or when you install the platform app from the secret store with `azureWorkloadIdentity.enable` set to `true`. The chart then writes the client id annotation itself. See [Using a Secret Store for the Platform App](/private-mendix-platform/helmfile-installation/#disable-provisioners).

    4. Add the following role assignments to the PMP-MI:

        * **Storage Blob Data Contributor** – This role permits Private Mendix Platform to read and write MDA blobs (upload deployment packages, read package metadata and SBOM contents). Private Mendix Platform requires the role to upload deployment packages. Read-only access is not sufficient. As a best practice, for increased security, this role should be scoped at the container level, although scoping it to the storage account is also permitted.
        * **Storage Blob Delegator** – This role permits Private Mendix Platform to delegate access to blobs by generating presigned (user delegation SAS) download URLs. It grants no data access of its own. MDA downloads may fail even when a blob data role is correctly assigned if Delegator is missing. This role must be scoped to the storage account.
    
    5. Optional: Add **customPodLabels** to the Mendix Operator to label the Private Mendix Platform pod with the proper configuration. This configuration allows Private Mendix Platform to get build artifacts from Azure Storage Blob.

        ```text
        kind: OperatorConfiguration
        metadata:
          name: mendix-operator-configuration
          namespace: {pmp-namespace}
        spec:
          customPodLabels:
            general:
                azure.workload.identity/use: "true"
        ```

        This step is not required when a storage plan already sets the label, or when `azureWorkloadIdentity.enable` or `secretProviderclass.azureparameters.useManagedIdentityForBlob` is `true`. The chart then sets `azure.workload.identity/use: "true"` on the platform pod.      
    
    6. Restart Private Mendix Platform to ensure that the labels are applied.

* **S3 Endpoint** – For example, `https://s3.ap-southeast-1.amazonaws.com`.
* **No Verify SSL** – Select this checkbox if you use your own bucket server, and its certificate is self-signed. Selecting this option adds *--no-verify-ssl* to the AWS CLI command to avoid failure.
* **S3 Bucket Name** – Your S3 bucket name, for example, *mybucket*.
* **Mda Location** – Your S3 bucket name's domain, for example, `https://mybucket.s3.ap-southeast-1.amazonaws.com`. This URL is used to access build artifacts, the whole path is: `Mda Location + Appid + Mda/Meta file`. Make sure that the S3 bucket is configured to allow anonymous access.
* **Region** – For example, `ap-southeast-1`.
* **Use K8S Secret** – Select whether you want to input the **Access Key ID** and **Secret Access Key**, or set them in a Kubernetes secret. Enable this setting to avoid showing sensitive credentials in a build pod.
* **Secret Name** – This setting is only applicable if you selected the **Use K8S Secret** checkbox. This is the secret name where you want to store the **Access Key ID** and **Secret Access Key**. Use the following command to create this secret, where your-namespace is the namespace that you specified in **Build Cluster Setting** > **Namespace**.

    ```text
    kubectl create secret generic mxplatform-awssecret -n your-namespace --from-literal=aws_access_key_id=your-aws-access-key-id --from-literal=aws_secret_access_key=your-aws-secret-access-key
    ```

* **Access Key ID** – This setting is only applicable if you did not select the **Use K8S Secret** checkbox. This value is used to access the S3 bucket.
* **Secret Access Key** – This setting is only applicable if you did not select the **Use K8S Secret** checkbox. This value is used to access the S3 bucket.
* **Storage Account, Container** – This setting is used to configure Azure Blob when the **Mda Storage Option** is set to **Azure Blob**.
* **Mda Location** – Your Azure Blob container's domain, for example, `https://your-storage-account.blob.core.windows.net/your-container`. This setting is only applicable if **Build OCI Image** is not selected. Make sure that the container's anonymous access level is set to **Blob**.

### Registering a Kubernetes Cluster {#register-cluster}

Before creating any environments, you must register your Kubernetes clusters by doing the following steps:

1. Click **Register New Cluster**.
2. Configure the following values:
    
    * **Cluster Name** – Specify a name for the cluster.
    * **API Server** – Specify your Kubernetes API server.
    * **Token** – You must first create a service account, cluster role, and cluster role binding in the cluster, and then get the service account's token. For reference, see the following shell script:

        ```text
        # create ServiceAccount, ClusterRole, and ClusterRoleBinding
        kubectl apply -f << EOF -
        apiVersion: v1
        kind: ServiceAccount
        metadata:
          name: mxplatform-cicd
          namespace: kube-system
        ---
        apiVersion: v1
        kind: Secret
        metadata:
          name: mxplatform-cicd
          namespace: kube-system
          annotations:
            kubernetes.io/service-account.name: mxplatform-cicd
        type: kubernetes.io/service-account-token
        ---
        apiVersion: rbac.authorization.k8s.io/v1
        kind: ClusterRole
        metadata:
          name: mxplatform-cicd
        rules:
        - apiGroups:
          - ""
          resources:
          - namespaces
          verbs:
          - list
        - apiGroups:
          - privatecloud.mendix.com
          resources:
          - storageplans
          verbs:
          - list
        - apiGroups:
          - privatecloud.mendix.com
          resources:
          - mendixapps
          verbs:
          - '*'
        ---
        apiVersion: rbac.authorization.k8s.io/v1
        kind: ClusterRoleBinding
        metadata:
          name: mxplatform-cicd
        subjects:
        - kind: ServiceAccount
          name: mxplatform-cicd
          namespace: kube-system
        roleRef:
          kind: ClusterRole
          name: mxplatform-cicd
          apiGroup: rbac.authorization.k8s.io
        EOF

        # get service account token:
        kubectl get secret mxplatform-cicd -nkube-system -o jsonpath='{.data.token}'|base64 -d
        # for openshift cluster
        kubectl get secret mxplatform-cicd -nkube-system -o jsonpath='{.metadata.annotations.openshift\.io/token-secret\.value}'
        ```

3. Optionally, enable the **Help Me** feature. For reference, see the following shell script:

    ```text
    # create ServiceAccount, ClusterRole, and ClusterRoleBinding
    kubectl apply -f << EOF -
    apiVersion: v1
    kind: ServiceAccount
    metadata:
      name: mxplatform-cicd
      namespace: kube-system
    ---
    apiVersion: v1
    kind: Secret
    metadata:
      name: mxplatform-cicd
      namespace: kube-system
      annotations:
        kubernetes.io/service-account.name: mxplatform-cicd
    type: kubernetes.io/service-account-token
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRole
    metadata:
        name: mxplatform-cicd
    rules:
    - apiGroups:
        - ""
        resources:
        - namespaces
        verbs:
        - list
    - apiGroups:
        - ""
        resources:
        - deployments
        verbs:
        - get
        - list
        - watch
    - apiGroups:
        - ""
        resources:
        - pods
        verbs:
        - get
        - list
    - apiGroups:
        - ""
        resources:
        - pods/log
        verbs:
        - get
    - apiGroups:
        - ""
        resources:
        - events
        verbs:
        - get
        - list
    - apiGroups:
        - privatecloud.mendix.com
        resources:
        - storageplans
        verbs:
        - list
    - apiGroups:
        - privatecloud.mendix.com
        resources:
        - mendixapps
        verbs:
        - '*'
    ---
    apiVersion: rbac.authorization.k8s.io/v1
    kind: ClusterRoleBinding
    metadata:
        name: mxplatform-cicd
    subjects:
    - kind: ServiceAccount
        name: mxplatform-cicd
        namespace: kube-system
    roleRef:
        kind: ClusterRole
        name: mxplatform-cicd
        apiGroup: rbac.authorization.k8s.io
    EOF

    # get service account token:
    kubectl get secret mxplatform-cicd -nkube-system -o jsonpath='{.data.token}'|base64 -d
    # for openshift cluster
    kubectl get secret mxplatform-cicd -nkube-system -o jsonpath='{.metadata.annotations.openshift\.io/token-secret\.value}'
    ```

4. Click **Save**.

5. Click the newly created cluster and expand it, and then click **Retrieve Namespace(s)** to retrieve all the namespace and storage plans, or **Manually Register Namespace**. 
    
    Namespaces without any storage plan are skipped. This step requires the Mendix Operator to be installed and configured. You can repeat this step as required to retrieve additional namespaces.

6. After the cluster is registered, create environments with the cluster, namespace and plans.

### Azure DevOps Server Builds {#azure-devops-server}

When the version control system is Azure DevOps Server (on-premises), the build pods clone the app from your server with the PAT of the user who starts the build. They need the following:

1. **DNS** – The build cluster resolves the server host name. A hosts entry on a single machine is not visible to the cluster.
2. **Network** – TCP 443 (or the server port) is open from the cluster's outbound addresses to the server.
3. **Build image** – pmp-pipeline-tools 0.11.1 or above. Earlier images fail with *Authentication failed* when the server offers Windows authentication (NTLM), which is the default for Azure DevOps Server.
4. **Certificate trust** – If the server certificate is not issued by a public CA, use a build image that trusts your CA (see below). Do not use **Skip SSL Verification** in production: it also switches off the certificate checks for the storage and registry calls.
5. **Secrets** – The build pod receives the user's Git token. Restrict read access to the build namespace.

#### Building an Image That Trusts Your CA

The build image trusts public CAs only and ignores `CACertificates` and the Operator custom CA secret. Build a derived image that adds your CA to its system trust store. You need one image per CA, and you rebuild it for every pmp-pipeline-tools release and every CA change. To build the image, follow these steps:

1. Find the image in **Admin Mode** > **Settings** > **Build** > **Build Utility** > **Build Pipeline Image** and pin a version tag.
2. Create a Dockerfile next to `customer-ca.crt`:

    ```text
    ARG BASE=private-cloud.registry.mendix.com/privateplatform/pmp-pipeline-tools:<TAG>
    FROM ${BASE}
    USER root
    COPY customer-ca.crt /etc/pki/ca-trust/source/anchors/customer-ca.crt
    RUN update-ca-trust extract
    USER mendix
    ```

3. Build and test it:

    ```text
    docker build -t <registry>/pmp-pipeline-tools-ca:<TAG> .
    docker run --rm --entrypoint sh <registry>/pmp-pipeline-tools-ca:<TAG> -c 'git ls-remote https://<host>/<collection>/<project>/_git/<repo> 2>&1 | head -3'
    ```

    The output must not contain *unable to get local issuer certificate*; an authentication message is fine here.

4. Push the image. If the registry needs credentials, create an image pull secret in the build namespace and enter it as **Pull Secret**.
5. In **Build Utility**, set **Build Pipeline Image** to the new image and **Skip SSL Verification** to off.
6. Run a build. The Git step must clone without a certificate error.

{{< expandable-table >}}

| Build Log | Cause |
| --- | --- |
| *Could not resolve host* | DNS |
| *unable to get local issuer certificate* | The image does not trust the CA, or the old image is still selected |
| *certificate is valid for ..., not ...* | The server certificate has no SAN for the host name |
| *Authentication failed* | Build image older than 0.11.1, or an invalid PAT |

{{< /expandable-table >}}

## Architecture of the CI/CD Pipeline

The diagram in this section presents the architecture and components of the pipeline. For more information, see [Build Images Setting](#build-images) above.

{{< figure src="/attachments/private-platform/pmp-cicd2.png" alt="Auto Detect Mx Runtime Version" class="no-border" >}}
