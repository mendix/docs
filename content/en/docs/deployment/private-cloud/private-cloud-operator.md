---
title: "Using Command Line to Deploy a Mendix App to a Mendix on Kubernetes Cluster"
linktitle: "Use CLI to Deploy"
url: /developerportal/deploy/private-cloud-operator/
description: "Describes the processes for using the Mendix Operator directly to deploy a Mendix app in Mendix on Kubernetes"
weight: 30
---

## Introduction

{{% alert color="warning" %}}
With the release of [Mendix Portable Runtime](/developerportal/deploy/portable-app-distribution-deploy/), Mendix is transitioning toward a container-native approach for packaging and running Mendix applications. As part of this shift, Mendix on Kubernetes Standalone will begin its deprecation journey by not supporting Mendix 12 and future Runtime versions. Standalone means using the Mendix Operator without connecting it to Mendix Portal or to Private Mendix Platform, for example by applying `MendixApp` CRs yourself as described on this page. Do not use Standalone for new deployments.

For supported alternatives, see [Mendix on Kubernetes Standalone Deprecation FAQ](/developerportal/deploy/private-cloud/standalone-deprecation-faq/) and [Mendix Portable Runtime: Deployment, Simplified](https://www.mendix.com/blog/mendix-portable-runtime/).
{{% /alert %}}

Once you have the Mendix Operator installed in a namespace of your Red Hat OpenShift, or other Kubernetes cluster (see [Creating a Mendix on Kubernetes Cluster](/developerportal/deploy/private-cloud-cluster/)), you can use it to control the deployment of your Mendix app using Mendix Custom Resources (CRs). The Mendix operator then creates the app container and builds the app inside the namespace, together with all the resources the app needs.

This document explains how to provide the CRs through the console or command line. This enables you to automate your deployment processes and perform advanced configuration.

Alternatively, you can use Mendix Portal to deploy the app, as described in [Deploying a Mendix App to a Mendix on Kubernetes Cluster](/developerportal/deploy/private-cloud-deploy/).

## Prerequisites for Deploying a Mendix App

* An OpenShift (version 3.11 or above), or Kubernetes platform – see [Supported Cluster Types](/developerportal/deploy/private-cloud-supported-environments/#supported-clusters) in *Supported Providers* for a full list
* Platform administration account
* **OpenShift CLI** installation if you are deploying on OpenShift (see [Getting started with the CLI](https://docs.openshift.com/container-platform/4.1/cli_reference/getting-started-cli.html) on the Red Hat OpenShift website for more information)
* **Kubectl** installation if you are deploying to another Kubernetes platform (see [Install and Set Up kubectl](https://kubernetes.io/docs/tasks/tools/install-kubectl/) on the Kubernetes webside for more information)
* A command line terminal. In Windows, this could be PowerShell or the Windows Command Prompt.
* The **deployment package** of a Mendix app made with version 8.0.0 (build 56467) or above

## Deploying a Mendix App with an Operator

You can deploy multiple Mendix apps to run in the same Kubernetes or OpenShift namespace. Apps will have an **Environment UUID** added when they are deployed to ensure that they are unique in the project; the name is required to identify the app when creating, modifying, or deleting it.

Follow the instructions below to deploy your app.

### Creating a Deployment Package

Create a deployment package (.mda) file from your app. It is this which is picked up by the CR configuration and deployed in a container to your namespace.

You can obtain the deployment package in a number of ways:

* within Studio Pro, by choosing the menu option **Project > Create Deployment Package…** – see [Create Deployment Package](/refguide/create-deployment-package-dialog/) for more information
* from the **Environments** page of your app in [Projects](https://projects.home.mendix.com/)
    {{< figure src="/attachments/deployment/private-cloud/private-cloud-operator/environments-create-mda.png" class="no-border" >}}
* through a CI/CD process, such as Jenkins.

The deployment package must be available over the internet without requiring authorization credentials, as these cannot be provided in the CR.

### Editing the CR {#edit-cr}

You need to create a file containing yml code and then configure it to create the CR for your app. Below is an example which can be used a reference purpose to create a mendix CR yaml file. Adapt this example as required for your own application.

```yaml
apiVersion: privatecloud.mendix.com/v1alpha1
kind: MendixApp
metadata:
  name: example-mendixapp
spec:
  database: # Specification of Database CR
    servicePlan: dev
  storage: # Specification of Storage CR
    servicePlan: dev
  mendixRuntimeVersion: 8.0.0 # Studio Pro version of the Mendix app
  sourceURL: https://example.com/example-app.mda # URL of App's source MDA or prebuilt OCI image
  appURL: example-mendixapp.k8s-cluster.example.com # URL to access the app
  tls: # Optional, can be omitted : set a custom TLS configuration, overriding the default operator configuration
    # Enable or disable TLS for the app
    enableTLS: true
    # Optional: name of an existing kubernetes.io/tls secret containing the TLS certificate
    secretName: example-mendixapp-cert
    # Optional: TLS certificate value (tls.crt)
    certificate: |-
      -----BEGIN CERTIFICATE-----
      [...]
      -----END CERTIFICATE-----
    # Optional: TLS key value (tls.key)
    key: |-
      -----BEGIN PRIVATE KEY-----
      [...]
      -----END PRIVATE KEY-----
  replicas: 1 # Number of replicas, set to 0 to stop all replicas
  resources: # Optional, can be omitted : set resources for Mendix Runtime container
    limits: # Upper limit - process will be stopped if it tries to use more
      cpu: 500m # 500 millicores - half of a vCPU
      memory: 512Mi # 512 megabytes - suitable for small-scale non-production apps
      ephemeral-storage: 256Mi # 256 megabytes - for temporary files such as generated Excel documents
    requests: # Lower limit - needs at least these resources
      cpu: 250m
      memory: 256Mi
      ephemeral-storage: 256Mi
  jvmMemorySettings: # Optional, can be omitted: set custom Java VM memory configuration
    heapLimit: 100Mi # set heap limit to 100 megabytes
  runtimeDeploymentPodAnnotations: # Optional, can be omitted : set custom annotations for Mendix Runtime Pods
    # example: inject the Linkerd proxy sidecar
    linkerd.io/inject: enabled
  serviceAnnotations: # Optional, can be omitted : specify the Service annotations
    # example: custom AWS CLB configuration
    service.beta.kubernetes.io/aws-load-balancer-backend-protocol: tcp
    service.beta.kubernetes.io/aws-load-balancer-ssl-cert: arn:aws:acm:eu-west-1:account:certificate/id
    service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "443"
  endpointAnnotations: # Optional, can be omitted : set custom annotations for Ingress or OpenShift Route objects
    # example: allow uploads of files up 100 MB in the NGINX Ingress Controller
    nginx.ingress.kubernetes.io/proxy-body-size: 100m
    # example: deny access to /rest-doc
    nginx.ingress.kubernetes.io/configuration-snippet: |
      location /rest-doc {
        deny all;
        return 403;
      }
  ingressClassName: alb # Optional, can be omitted : specify the Ingress class
  ingressPath: "/" # Optional, can be omitted : specify the Ingress path. Anything other than "/" or "/*" will be ignored as Mendix applications don't support path based routing
  ingressPathType: ImplementationSpecific # Optional, can be omitted : specify the Ingress pathType
  topologySpreadConstraints: # Optional, can be omitted : specify Kubernetes topology spread constraints
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: DoNotSchedule
      labelSelector:
        matchLabels:
          privatecloud.mendix.com/app: example-mendixapp
  runtime: # Configuration of the Mendix Runtime
    logAutosubscribeLevel: INFO # Default logging level
    mxAdminPassword: V2VsYzBtZSE= # base64 encoded password for MendixAdmin user. In this example, 'Welc0me!'; can be left empty keep password unchanged
    debuggerPassword: V2VsYzBtZSE= # base64 encoded password for debuggerPassword. In this example, 'Welc0me!';
    dtapMode: P # Security & runtime mode: P for production, D for development
    logLevels: # Optional, can be omitted : set custom log levels for specific nodes
      NodeOne: CRITICAL
      NodeTwo: DEBUG
    logFormatType: json # Optional, can be omitted : specify the log format
    microflowConstants: # Optional, can be omitted : set values for microflow constants
      MyFirstModule.Constant: "1234"
      Atlas_UI_Resources.Atlas_UI_Resources_Version: "2.5.4"
    scheduledEventExecution: SPECIFIED # Optional, can be omitted: specify which scheduled events should be enabled: ALL/NONE/SPECIFIED
    myScheduledEvents: # List which scheduled events should be enabled; should only be used if scheduledEventExecution is set to SPECIFIED
      - MyFirstModule.MyScheduledEvent
    # Mendix Runtime Jetty options, in JSON format; validated and applied by the mx-m2ee-sidecar container
    jettyOptions: |-
      {
        "max_form_content_size": 10485760,
        "use_blocking_connector": false
      }
    environmentVariables: # Optional, can be omitted : set environment variables for the Mendix Runtime container
      - name: MY_ENVIRONMENT_VARIABLE # name of the environment variable
        value: debug # value of the environment variable
        # valueFrom can be used instead of value to load values from a Secret:
        #valueFrom:
        #  secretKeyRef:
        #    name: proxy-secret
        #    key: java-proxy-secret
      - name: JAVA_TOOL_OPTIONS # name of the environment variable
        value: -Dhttp.proxyHost=10.0.0.100 -Dhttp.proxyPort=8080 -Dhttps.proxyHost=10.0.0.100 -Dhttps.proxyPort=8443 -Dhttp.nonProxyHosts="localhost|host.example.com"
    clientCertificates: # Optional, can be omitted : set client certificates for TLS authentication
      - key: Q0VSVElGSUNBVEU= # base64-encoded PKCS12 certificate
        password: Q2hhbmdlLW1lNDI= # base64-encoded password for the certificate, cannot be empty
        pinTo: # Optional, list of web services or domain names where this certificate should be used
        - "www.example.com"
        - "service.www.example.com"
      - certificateSecret: "example-api-secret" # use the example-api-secret Kubernetes secret as a client certificate for TLS authenticaiton
    # All custom Mendix Runtime parameters go here, in JSON format; validated and applied by the mx-m2ee-sidecar container
    customConfiguration: |-
      {
        "ApplicationRootUrl": "https://myapp1-dev.mendix.example.com"
      }
  runtimeMetricsConfiguration: # Optional, can be omitted : set Runtime metrics configuration
    mode: native # Metrics collection mode : native or compatibility
    interval: "PT1M" # Optional, can be omitted : set Prometheus scrape interval
    mxAgentConfig: |- # Optional, can be omitted : specify configuration for collecting additional metrics
      {
        …
      }
    mxAgentInstrumentationConfig: |- # Optional, can be omitted : specify instrumentation configuration for collecting additional metrics
      {
        …
      }
  runtimeLeaderSelection: assigned # Optional, can be omitted : specify how the leader node will be selected
  customPodLabels: # Optional: custom pod labels
    general: # Optional: general pod labels (applied to all app-related pods)
      azure.workload.identity/use: "true" # Example: enable Azure Workload Identity
  customPodNodeSelector: # Optional: custom pod nodeSelector
    general: # Optional: general pod nodeSelector (applied to all app-related pods)
      eks.amazonaws.com/compute-type: auto # Example: use Amazon EKS Auto Mode
  runtimeLicenseProduct: # Optional: Specify the type of product required for the Runtime License. This is applicable when PCLM is used for licensing. By default, the value is set to Standard, if left empty
  deploymentStrategy: # Optional: Specify a deployment strategy to reduce app downtime
    switchoverThreshold: 50%
    rollingUpdate:
      maxSurge: 0
      maxUnavailable: 50%
  podDisruptionBudget: # Optional: Specify a pod disruption budget to reduce app downtime
    # Kubernetes doesn't allow specifying both maxUnavailable and minAvailable at the same time:
    # https://kubernetes.io/docs/tasks/run-application/configure-pdb/#specifying-a-poddisruptionbudget
    maxUnavailable: 2 # Example: do not disrupt more than 2 pods at the same time
    # minAvailable: 50% # Example: make sure that at least 50% of pods are available
  runtimeReadOnlyRootFilesystem: true # Optional: specify if the Mendix Runtime container should use a read-only root filesystem
```

You must make the following changes:

* **name**: - You can deploy multiple apps in one project and namespace. The app name in the CR does not need to match the app name in the mda and will have an **Environment UUID** added when it is deployed to ensure that it is unique in the project. For more information, see [Reserved Names for Mendix Apps](#reserved-names).
* **database/storage** - Ensure that these have the correct **Database Plan** and **Storage Plan**. They must have the same names that you [registered in the namespace](/developerportal/deploy/standard-operator/#configure-namespace).
* **mendixRuntimeVersion** - The full runtime version of the app. In Operator versions 2.15.0 and 2.15.1, this field is not read, but must still be specified. From Operator version 2.16.0 onwards, this field does not need to be specified.
* **sourceURL** - An HTTP or HTTPS URL specifying the location of the deployment package. The location must be accessible from your cluster without any authentication; use expiring URLs for security. Alternatively, to deploy an existing app image built by the Mendix Operator, specify it using an `oci-image://` schema.
* **appURL** - Optional. The endpoint where you can connect to your running app. Must be a URL which is supported by your platform.
* **tls** - Optional. The TLS configuration. Overrides the default Mendix Operator network configuration.
* **enableTLS** - Allows you to enable or disable TLS for the Mendix app's Ingress or OpenShift Route.
* **secretName** - Optional. The name of an existing `kubernetes.io/tls` secret containing the TLS certificate. If left blank, the default TLS certificate from the Ingress Controller or OpenShift Router is used. Cannot be used together with **certificate** and **key**.
* **certificate** and **key** - Not recommended for production environments. Provide the `tls.crt` and `tls.key` values directly. Cannot be used together with **secretName**.
* **replicas** - By default, one replica is started when you deploy your app.
* **resources** - Change the minimum and maximum container resources your app requires.
* **jvmMemorySettings** - Change the JVM memory configuration. For more information, see [JVM memory tuning](/developerportal/deploy/private-cloud-jvm-memory-tuning/).
* **serviceAnnotations** - Set custom annotations for network Services. These annotations are applied on top of [default annotations](/developerportal/deploy/private-cloud-cluster/#advanced-network-settings) from `OperatorConfiguration`.
* **endpointAnnotations** - Set custom annotations for Ingress (or OpenShift Route) objects. These annotations are applied on top of [default annotations](/developerportal/deploy/private-cloud-cluster/#advanced-network-settings) from `OperatorConfiguration`.
* **ingressPath** - Specify a custom Ingress path. This overrides the [default ingress path](/developerportal/deploy/private-cloud-cluster/#advanced-network-settings) from `OperatorConfiguration`.
* **ingressPathType** - Specify a custom Ingress class name. This overrides the [default ingress pathType](/developerportal/deploy/private-cloud-cluster/#advanced-network-settings) from `OperatorConfiguration`.
* **topologySpreadConstraints** - Specify Kubernetes [topology spread constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/) for the app's runtime pods. Specify only constraints that are supported by your cluster.
* **logAutosubscribeLevel** - Change the default logging level for your app. The standard level is `INFO`  and other possibilities are `TRACE`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, and `CRITICAL`.
* **mxAdminPassword** - Change the password for the MxAdmin user. It must follow the [password requirements](/refguide/password-policy/) specified in the Mendix model. If you leave this field blank, no MxAdmin user will be created; if the MxAdmin user already exists, the current password will remain unchanged.
* **debuggerPassword** – Optional. Provide the password for the debugger. Setting an empty `debuggerPassword` disables the debugging features. In order to connect to the debugger in Studio Pro, enter the debugger URL as `<AppURL>/debugger/`. You can find further information in [Debugging Microflows Remotely](/refguide/debug-microflows-remotely/).
* **dtapMode** - For app development, for example acceptance testing, select **D**. For production deployments, select **P**.
* **runtimeLicenseProduct** - This setting is applicable to PCLM licenses. If the product type for the license is anything other than Standard, then the value of the Product type needs to be set here. For more information, see [PCLM Runtime License Product](/developerportal/deploy/private-cloud/private-cloud-license-manager/)

    {{% alert color="warning" %}}Your app can only be deployed to a production environment if [security in the app is set on](/refguide/app-security/). {{% /alert %}}

    If you have an offline Runtime license, you can configure it by adding a **runtimeLicense** section within the **runtime** section and setting **LicenseId** and **LicenseKey** to the values received from Mendix Support:

    ```yaml
    apiVersion: privatecloud.mendix.com/v1alpha1
    kind: MendixApp
    metadata:
      name: example-mendixapp
    spec:
      runtime:
        # add this section to the existing runtime configuration
        runtimeLicense: # Mendix Runtime License configuration
          type: offline # Set to offline
          id: LicenseId # Offline LicenseId (UUID) value provided by Mendix Support
          key: LicenseKey # Offline LicenseKey value provided by Mendix Support
    ```

* **logLevels** - Set custom logging levels for specific log nodes in your app. Valid values are: `TRACE`, `DEBUG`, `INFO`, `WARNING`, `ERROR`, and `CRITICAL`.
* **logFormatType** - Specify the log format of Mendix apps. Valid values are `plain` (default) and `json`. For more information, see the [runtime log format](/developerportal/deploy/private-cloud-cluster/#runtime-log-format) documentation.
* **microflowConstants** - Set values for microflow constants. Mendix Operator 2.14.0 (and earlier versions) need all app constants to be specified if **dtapMode** is set to `P`. Operator 2.15.0 (and newer versions) will use default values for any constants that are not specified here.
* **scheduledEventExecution** - Choose which scheduled events should be enabled. Valid values are `ALL`, `NONE`, and `SPECIFIED`.
* **myScheduledEvents** - List scheduled events which should be enabled. Can only be used when **scheduledEventExecution** is set to `SPECIFIED`.
* **jettyOptions** and **customConfiguration** - If you have any custom Mendix Runtime parameters, you must add them to this section. Otions for the Mendix runtime must be provided in JSON format. See the examples in the CR for the correct format and the information below for more information on [setting app constants](#set-app-constants) and [configuring scheduled events](#configure-scheduled-events).
* **environmentVariables** - Set the environment variables for the Mendix app container, and JVM arguments through the `JAVA_TOOL_OPTIONS` environment variable.
* **clientCertificates** - Specify client certificates to be used for TLS calls to Web Services and REST services.
   
    * When **key** and **password** are specified, will use the client TLS certificate specified directly in the **MendixApp** CR.
    * When **certificateSecret** is specified without a **key** and **password**, will load a client TLS certificate from the specified Kubernetes Secret. This feature requires Mendix Operator 2.27 or newer.

* **runtimeMetricsConfiguration** - Specify how metrics should be collected. Any non-empty values override the [default values](/developerportal/deploy/private-cloud-cluster/#customize-runtime-metrics) from `OperatorConfiguration`. Refer to [Monitoring Environments in Mendix on Kubernetes](/developerportal/deploy/private-cloud-monitor/) for details on how to monitor your environment.
* **runtimeLeaderSelection** - Specify how the leader replica should be selected. The following options are available:
    * `assigned` (default mode) - The `master` deployment runs one leader replica, while the `worker` deployment runs all additional replicas.
    * `none` - Do not run any leader replicas, `master` deployment is scaled down to zero. This mode requires a specific infrastructure configuration. Contact Mendix Expert Services before using this feature.
    * `leaderless` - A mode where the nodes dynamically choose a leader. This feature is in preview mode. It requires Mendix Runtime 10.24 or newer, and Mendix Operator 2.23 or newer.
* **customPodLabels** - Specify additional pod labels. Avoid using labels that start with the `privatecloud.mendix.com/` prefix.
    * **general** - Specify additional labels for all pods of the app.
* **customPodNodeSelector** - Specify the pod `nodeSelector` configuration.
    * **general** - Specify `nodeSelector` configuration for all pods of the app.
* **deploymentStrategy** - Specify parameters for the deployment strategy. For more information, see the [reduced downtime deployment](/developerportal/deploy/private-cloud-reduced-downtime/#deployment-strategy) documentation.
* **podDisruptionBudget** - Specify parameters for the pod disruption budget. For more information, see the [reduced downtime deployment](/developerportal/deploy/private-cloud-reduced-downtime/#pod-disruption-budget) documentation.
* **runtimeReadOnlyRootFilesystem** - Specify if the Runtime container should mount the root filesystem in [read-only mode](/developerportal/deploy/private-cloud-cluster/#readonlyrootfs).

#### Setting App Constants{#set-app-constants}

The constant name is equal to `{module-name}.{constant-name}` where {module-name} is the name of the Mendix app module containing the constant,
and {constant-name} is the name of the constant. The constant name will also be visible in the constant properties (UnitTesting.RemoteApiEnabled in this example):

{{< figure src="/attachments/deployment/private-cloud/private-cloud-operator/constant-name.png" class="no-border" >}}

Set the constant values in the **microflowConstants** value in **runtime**. For example:

```yaml
apiVersion: privatecloud.mendix.com/v1alpha1
kind: MendixApp
metadata:
  name: example-mendixapp
spec:
  runtime:
    microflowConstants:
      MyFirstModule.Constant: "1234"
      MyModule.AnotherConstant: "true"
```

{{% alert color="info" %}}
The app constants can be defined in two ways, one is through Custom Runtime Settings, and other is through Microflow constants. If values are set in both, then the value from Microflow constants will always take precedence.

{{% /alert %}}

#### Configuring Scheduled Events{#configure-scheduled-events}

To disable execution of all scheduled events, set the **scheduledEventExecution** value to `NONE` in **runtime**.

To enable execution of all scheduled events, set the **scheduledEventExecution** value to `ALL` in **runtime**.

To enable execution for specific scheduled events, set the **scheduledEventExecution** value to `SPECIFIED` in **runtime**.
Specify which events should be enabled by listing their full names in the **myScheduledEvents** value in **runtime**.

For example, to enable the execution of event `EventOne` in module `MyFirstModule` and event `EventTwo` in `MySecondModule`,
set the **myScheduledEvents** list to `MyFirstModule.EventOne`, `MySecondModule.EventTwo`:

```yaml
apiVersion: privatecloud.mendix.com/v1alpha1
kind: MendixApp
metadata:
  name: example-mendixapp
spec:
  runtime:
    scheduledEventExecution: SPECIFIED
    myScheduledEvents:
      - MyFirstModule.EventOne
      - MySecondModule.EventTwo
```

The **MyScheduledEvents** value should be removed from **customConfiguration** if **ScheduledEventExecution** is set to `ALL` or `NONE`.

#### Loading Client Certificates from a Kubernetes Secret {#client-cert-from-k8s-secret}

Instead of providing a client certificate directly in the MendixApp CR, Mendix Operator 2.27.0 (and newer versions) can load the client certificate from an existing Kubernetes secret.

1. Create a Kubernetes secret with the following contents:

    ```yaml
    kind: Secret
    apiVersion: v1
    metadata:
      # Specify the secret name
      name: example-api-secret
      annotations:
        # Specify that this secret is safe to use as a Mendix app environment client cert
        privatecloud.mendix.com/environment-client-cert: 'true'
    stringData:
      # base64-encoded PKCS12 certificate
      key: Q0VSVElGSUNBVEU=
      # base64-encoded password for the certificate, cannot be empty
      password: Q2hhbmdlLW1lNDI=
      # Optional, list of web services or domain names where this certificate should be used
      pinTo: "www.example.com,service.www.example.com"
    ```

2. To allow an application to use the secret, ensure that it has the `privatecloud.mendix.com/environment-client-cert: true` annotation. For security reasons, any secret referenced by a MendixApp CR but without this annotation cannot be attached to environments.

{{% alert color="info" %}}
This example provides contents of a Kubernetes secret as a `stringData`, and Kubernetes will base64-encode the contents again when viewing the secret contents.

If you read the secret and see `data` instead of `stringData`, the values of the `key` and `password` fields will be base64-encoded twice.

This ensures that a binary PKCS12 file can be safely stored and edited as a plaintext string.
{{% /alert %}}

```yaml
apiVersion: privatecloud.mendix.com/v1alpha1
kind: MendixApp
metadata:
  name: example-mendixapp
spec:
  runtime:
    clientCertificates:
      # Specify the name of the secret created above
      - certificateSecret: "example-api-secret"
```

The **MyScheduledEvents** value should be removed from **customConfiguration** if **ScheduledEventExecution** is set to `ALL` or `NONE`.

### Building and Deploying Your App

You now need to supply the CR you have just created to the platform so that the Mendix Operator can use it to build and deploy the app.

You can do this in one of two ways:

* via the CLI
* for OpenShift, you can use the [OpenShift console](#openshift-console)

#### Processing the CR in the CLI

To submit the CR via a CLI you will need a file containing the YML you created in [Editing the CR](#edit-cr), above.

##### Kubectl in the CLI

To build and deploy your app using AWS-EKS or other Kubernetes platform execute the following command:

```shell
kubectl apply -f {File containing the CR} -n {namespace where app is being deployed}
```

##### OpenShift CLI

To build and deploy your app using the OpenShift CLI, do the following:

1. Paste the OpenShift login command into your command line terminal as described in the first few steps of the [Signing in to Open Shift](/developerportal/deploy/standard-operator/#openshift-signin) section of *Creating a Mendix on Kubernetes Cluster*.
2. Switch to the project where you've deployed the Mendix Operator using the command `oc project {my-project}` where {my-project} is the name of the project where the Mendix Operator is deployed.
3. Paste the following command into your command line terminal:

```shell
oc apply -f {File containing the CR} -n {namespace where app is being deployed}
```

#### Process the CR in the OpenShift Console{#openshift-console}

To build and deploy your app using the OpenShift Console, do the following:

1. Sign in to the OpenShift Console.
2. Go to your project.
3. Click the **Add** button, and select **Import YAML**.

    {{< figure src="/attachments/deployment/private-cloud/private-cloud-operator/image1.png" class="no-border" >}}

4. In the **Import YAML** page, enter/paste the YML you prepared in [Editing the CR}(#edit-cr), above.
5. Click the **Create** button.

    {{< figure src="/attachments/deployment/private-cloud/private-cloud-operator/image2.png" class="no-border" >}}

Mendix Operator will now pick up the YAML and deploy your app.

### Monitoring the Build Process.

The YAML window will report the status of the app build. Note that it can take up to ten minutes for all the statuses to reach ready.

The following statuses will be reported:

* **appState** – The status of your app (Started or Stopped)
    * This will also return the **appURL** which you can use to reach your app
* **buildStatus** – Ready
* **databaseStatus** – Ready
* **mendixAppState** – Ready
* **networkStatus** – Ready
* **runtimeStatus** – Ready
* **storageStatus** – Ready
* **serviceAccountStatus** - attached

### Starting and Stopping Your App

You can start and stop your app through the CR you supplied to deploy your app. See section [Edit the CR](#edit-cr), above, for the full CR.

To stop your app when it is running, set the value of **replicas** to zero.

To start your app when it is stopped, set the value of **replicas** to be non-zero.

The value set in **replicas** will only be applied once the runtime status is **Ready**. If the runtime is waiting for another action to complete (for example, provisioning the database), then it will apply the replicas value once all other actions have been completed.

## Current Limitations

### Reserved Names for Mendix Apps{#reserved-names}

Names beginning **mendix-** cannot be used for your own apps as they are reserved for use by the Mendix Operator.

All names beginning **openshift-** are reserved for use by OpenShift if you are deploying to an OpenShift cluster.

### ApplicationRootUrl Needs to be Set Manually

In some cases, your Mendix app will need to know its own URL – for example when using SSO or sending emails.

For this to work properly, you need to set the [ApplicationRootUrl variable](/refguide/custom-settings/general-settings/#applicationrooturl-section) in `customConfiguration` to the app's URL. For example:

```yaml
apiVersion: privatecloud.mendix.com/v1alpha1
kind: MendixApp
metadata:
  name: example-mendixapp
spec:
  runtime:
    # Add the ApplicationRootUrl value here
    customConfiguration: |-
      {
        "ApplicationRootUrl": "https://myapp1-dev.mendix.example.com"
      }
```

{{% alert color="info" %}}
If you change `appURL`, you should also update the `ApplicationRootUrl` value.

Note that the `appURL` is a domain name (without a schema or path), while `ApplicationRootUrl` should be a HTTP URL with an http:// or https:// prefix.
{{% /alert %}}
