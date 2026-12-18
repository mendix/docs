---
title: "Installation Reference"
url: /private-mendix-platform/installation-reference/
description: "Documents the required and optional components used in Private Mendix Platform installation."
weight: 18
---

## Introduction

The following reference document presents a list of required and optional components of Private Mendix Platform.

## Images

| Image | Description | Required |
| --- | --- | --- 
| `privatecloud-license-manager` | Private Cloud License Manager (PCLM) | Required |
| `mendix-operator` | Mendix Operator | Required |
| `image-builder` | Builds app container images | Required |
| `mendix-private-platform` | Mendix Platform application runtime | Required |
| `mx-m2ee-sidecar` | M2EE sidecar for app pods | Required |
| `mxpc-test` | Private Cloud connectivity/validation tests | Required |
| `pmp-pipeline-tools` | PMP deployment pipeline tooling | Required |
| `app-building-blocks` | App runtime and JRE base layers - pull the versions matching your app deployment requirements | Per deployment |
| `storage-provisioner` | Provisions app databases and file storage - pull the variants matching your database and storage requirements | Per deployment |
| `kubernetes-agent` | Cluster agent - used in Interactor-Agent mode | Optional |
| `interactor` | Interactor service - used in Interactor-Agent mode | Optional |
| `interactor-bridge` | Interactor bridge - used in Interactor-Agent mode | Optional |
| `privatecloud-authenticator` | Authenticator service - used in Interactor-Agent mode | Optional |
| `privatecloud-collector` | Collector service - used in Interactor-Agent mode | Optional |
| `mxplatform-kube-agent` | Build agent for mxplatform | Optional |
| `maia-appgen` | Maia AI AppGen service - required only if Maia features are used | Optional |
| `maia-llm-gateway` | Maia LLM Gateway service - required only if Maia features are used | Optional |
| `document-generation-service` | PDF document generation service | Optional |
| `svix-server` | Webhook delivery service (upstream image `svix/svix-server`) | Optional |

### Registry Paths

* `registry.mendix.com/private-cloud/ (license-manager, operator, image-builder, m2ee-sidecar, storage-provisioner, app-building-blocks, kubernetes-agent, interactor, interactor-bridge, authenticator, collector)`
* `registry.mendix.com/private-platform/ (mxpc-test, pmp-pipeline-tools, mxplatform-kube-agent, mendix-private-platform)`
* `registry.mendix.com/maia/ (maia-appgen, maia-llm-gateway)`
* `registry.mendix.com/docgen/ (document-generation-service)`, Docker Hub
* `svix/ (svix-server)`

## Charts

{{< expandable-table >}}

| Component | Description | Namespace | Required | ServiceAccount |
| --- | --- | --- | --- | --- |
| `mx-privatecloud-operator-installer` | Mendix Operator installer | Independent | Required | created by chart |
| `mx-privatecloud-operator-crd` | Mendix Operator CRDs | Cluster-scoped | Required | N/A |
| `mx-privatecloud-license-manager` | Private Cloud License Manager (PCLM) | Shared | Required | `mendix-pclm` (created by chart) |
| `installer-config` | Shared installer configuration | Shared | Required | N/A |
| `mxplatform` | Mendix Platform application (MendixApp CR) | Shared | Required | `mxplatform` (created by chart or operator) |
| `mx-privatecloud` | Private Cloud services (authenticator, collector, interactor, bridge) - used in Interactor-Agent mode | Shared | Optional | `mx-privatecloud` (created by chart) |
| `mxplatform-kube-agent` | Build agent for mxplatform | Independent | Optional | `mxplatform-kube-agent` (created by chart) |
| `maia-appgen` | Maia AI AppGen service | Shared | Optional | `maia-appgen` (created by chart) |
| `maia-llm-gateway` | Maia LLM Gateway service for routing LLM requests | Shared | Optional | `maia-llm-gateway` (created by chart) |
| `mx-private-document-generation` | PDF document generation service | Independent | Optional | `mx-private-document-generation` (created by chart) |
| `svix-server` | Webhook delivery service | Shared | Optional | `svix` (created by chart) |

{{< /expandable-table >}}

### Pull Command

```bash
helm pull oci://registry.mendix.com/private-cloud/charts/<chart> --version <version>
```

### Registry Paths

* `private-cloud/charts/` (operator-installer, operator-crd, license-manager, mx-privatecloud)
* `private-platform/charts/` (mxplatform, mxplatform-kube-agent, installer-config, svix-server)
* `maia/charts/` (maia-appgen, maia-llm-gateway)
* `docgen/charts/` (mx-private-document-generation)

## Custom Artifacts

{{< expandable-table >}}

| Artifact | Description | Required |
| --- | --- | --- |
| `installer-helmfile` | Tarball containing the helmfile and `helmfile-config` sample values | Required |

{{< /expandable-table >}}

### Address

* `registry.mendix.com/private-platform/installer-helmfile:<version>`

## Component Configurations

The following configurations are component-specific.

### Mx-privatecloud-license-manager

This is the Private Cloud License Manager (PCLM) component. It is required for Private Mendix Platform deployment. It manages licenses for Mendix applications running in Private Cloud.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `enable` | Boolean | Yes | Enable PCLM deployment |
| `image.registry` | string | No | Container registry URL (uses the global value if not specified) |
| `image.name` | string | Yes | The image name |
| `image.tag` | string | Yes | Image tag (version) |
| `jwt_secret` | string | No | The JWT secret for license token signing (auto-generated if empty) |

{{< /expandable-table >}}

#### Database Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `db.type` | string | Yes | Database type: `postgres` or `sqlserver` |
| `db.strict_tls` | Boolean | No (default: `false`) | Enable strict TLS for database connection |
| `db.ssl_root_cert` | string | Conditional | The SSL root certificate in PEM format; required when `strict_tls` is set to `true` |

{{< /expandable-table >}}

##### PostgreSQL Configuration

The following settings are used when `db.type` is set to `postgres`.

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `db.postgres.host` | string | Yes | The PostgreSQL host |
| `db.postgres.port` | number | No (default: `5432`) | The PostgreSQL port |
| `db.postgres.name` | string | Yes | The PostgreSQL database name |
| `db.postgres.user` | string | Yes | The PostgreSQL username |
| `db.postgres.password` | string | Conditional | The PostgreSQL password; required only when not using Azure Workload Identity (when `azureWorkloadIdentity.enable` is set to `false`) or AWS IRSA (when `awsIRSA.enable` is set to `false`) for IAM-based database authentication |

{{< /expandable-table >}}

##### SQL Server Configuration

The following settings are used when `db.type` is set to `sqlserver`.

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `db.sqlserver.host` | string | Yes | The SQL Server host |
| `db.sqlserver.port` | number | No (default: `1433`) | The SQL Server port |
| `db.sqlserver.name` | string | Yes | The SQL Server database name |
| `db.sqlserver.user` | string | Yes | The SQL Server username |
| `db.sqlserver.password` | string | Conditional | The SQL Server password; required only when not using Azure Workload Identity (when `azureWorkloadIdentity.enable` is set to `false`) or AWS IRSA (when `awsIRSA.enable` is set to `false`) for IAM-based database authentication |

{{< /expandable-table >}}

##### Bootstrap User Configuration

{{% alert color="info" %}}
Bootstrap user credentials must match the configuration in both Mendix Operator and `mxplatform`.

Operator user credentials (`operator_user` and `operator_password`) must exactly match the `licenseManager.username` and `licenseManager.password` in your Mendix Operator installation values. A mismatch will prevent the Operator from obtaining licenses.

Admin user credentials (`admin_user` and `admin_password`) must exactly match the `pclm.username` and `pclm.password` in your `mxplatform` configuration. A mismatch will prevent `mxplatform` from obtaining licenses.
{{% /alert %}}

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `bootstrap_users.admin_user` | string | Yes | The Administrator user name |
| `bootstrap_users.admin_password` | string | Yes | The Administrator password |
| `bootstrap_users.create_operator_user` | Boolean | Yes | Set to true to create the Operator user |
| `bootstrap_users.operator_user` | string | Yes | The Operator username; must match the Mendix Operator configuration |
| `bootstrap_users.operator_password` | string | Yes | The Operator password; must match the Mendix Operator configuration |

{{< /expandable-table >}}

##### Ingress Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `ingress.enabled` | Boolean | No (default: `false`) | Enable ingress for external access |
| `ingress.host` | string | Conditional | The hostname for the PCLM web UI |
| `ingress.ingressClassName` | string | Conditional | The Ingress class name (for example, `nginx`) |
| `ingress.annotations` | object | No | Additional ingress annotations |
| `ingress.labels` | object | No | Additional ingress labels |

{{< /expandable-table >}}

##### TLS Configuration for Ingress

{{< expandable-table >}}

| Field | Type | Required | Default | Description |
| --- | --- | --- | --- | --- |
| `ingress.enableTLS` | Boolean | No | `false` | Set to `true` to enable TLS termination at ingress. |
| `ingress.tlsSecretName` | string | Conditional | "" | Kubernetes Secret name containing TLS certificate. Required if `ingress.enableTLS: true`. |

{{< /expandable-table >}}

##### Workload Identity Configuration

For passwordless database authentication using cloud-native identity, configure the following settings.

###### Azure Workload Identity

{{< expandable-table >}}

| Field | Type | Description |
| --- | --- | --- |
| `azureWorkloadIdentity.enable` | Boolean | Enable Azure Workload Identity |
| `azureWorkloadIdentity.clientID` | string | Azure Managed Identity Client ID |

{{< /expandable-table >}}

###### AWS IRSA (IAM Roles for Service Accounts)

{{< expandable-table >}}

| Field | Type | Description |
| --- | --- | --- | 
| `awsIRSA.enable` | Boolean | Enable AWS IRSA |
| `awsIRSA.roleArn` | string | AWS IAM Role ARN |

{{< /expandable-table >}}

{{% alert color="info" %}}
Component-level workload identity configuration overrides global settings.
{{% /alert %}}

##### Example Configurations

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

The following is an example of basic setup with static credentials:

```text
mx-privatecloud-license-manager:
  enable: true
  image:
    name: "privatecloud-license-manager"
    tag: "0.11.0"
  # JWT secret (leave empty to auto-generate)
  jwt_secret: ""
  # Database configuration
  db:
    type: "postgres"
    postgres:
      host: "postgres.example.com"
      port: 5432
      name: "pclm"
      user: "pclm_user"
      password: "StrongPassword123"
    strict_tls: false
  # Bootstrap users - MUST match operator installation
  bootstrap_users:
    admin_user: "administrator"
    admin_password: "AdminPassword123"
    create_operator_user: true
    operator_user: "operatoruser"      # Must match operator licenseManager.username
    operator_password: "operatorpass"  # Must match operator licenseManager.password
  ingress:
    enabled: false
```

The following is an example of an SSL/TLS database connection:

```text
mx-privatecloud-license-manager:
  enable: true
  image:
    name: "privatecloud-license-manager"
    tag: "0.11.0"
  jwt_secret: ""
  db:
    type: "postgres"
    postgres:
      host: "auto-infra-azure-postgre-db.postgres.database.azure.com"
      port: 5432
      name: "pclm"
      user: "postgres"
      password: "StrongPassword123"
    strict_tls: true  # Enable strict TLS validation
    ssl_root_cert: |
      -----BEGIN CERTIFICATE-----
      MIIDjjCCAnagAwIBAgIQAzrx5qcRqaC7KGSxHQn65TANBgkqhkiG9w0BAQsFADBh
      ... (Azure PostgreSQL DigiCert Global Root G2 certificate)
      -----END CERTIFICATE-----
  bootstrap_users:
    admin_user: "administrator"
    admin_password: "AdminPassword123"
    create_operator_user: true
    operator_user: "operatoruser"
    operator_password: "operatorpass"
  ingress:
    enabled: false
```

The following example uses Azure Workload Identity with passwordless database authentication:

```text
mx-privatecloud-license-manager:
  enable: true
  image:
    name: "privatecloud-license-manager"
    tag: "0.11.0"
  # Enable Azure Workload Identity for passwordless database access
  azureWorkloadIdentity:
    enable: true
    clientID: "cf85d643-0de1-477a-9d1b-647882fd44e0"  # Managed Identity Client ID
  jwt_secret: ""
  db:
    type: "postgres"
    postgres:
      host: "auto-infra-azure-postgre-db.postgres.database.azure.com"
      port: 5432
      name: "pclm"
      user: "pclm-database-identity"  # Azure AD database user
      password: ""  # Empty - authentication via Managed Identity
    strict_tls: true
    ssl_root_cert: |
      -----BEGIN CERTIFICATE-----
      ... (Azure PostgreSQL certificate)
      -----END CERTIFICATE-----
  bootstrap_users:
    admin_user: "administrator"
    admin_password: "AdminPassword123"
    create_operator_user: true
    operator_user: "operatoruser"
    operator_password: "operatorpass"
  ingress:
    enabled: false
```

#### Service URL

The PCLM service is accessible within the cluster at the following:

* Service name - `mx-privatecloud-license-manager`
* Port - 80 (HTTP)
* Full URL - `http://mx-privatecloud-license-manager` (when in same namespace)

This URL is used by the following:

* Mendix Operator (for obtaining licenses)
* `mxplatform` (configured through the `pclm.serviceUrl` field)

### Mx-privatecloud

The following configurations apply to Mendix Private Cloud core services (Authenticator, Collector, Interactor, Interactor-bridge).

#### Quick Deployment Scenarios

Refer to the following list for a quick summary of the supported deployment scenarios and the required configuration.

* Basic setup

    Set the database credentials for authenticator and collector, and then configure NATS.

* Database with SSL/TLS

    Set `dbssl` to `true` and provide a `dbca` certificate.

* External agents

    Enable `interactor_bridge.ingress` with a host name.

* AWS RDS IAM Authentication (Passwordless)

    Enable `awsIRSA` with `roleArn` and leave the database passwords empty.

* Azure Managed Identity Database Auth (Passwordless)

    Enable `azureWorkloadIdentity` and leave the database passwords empty.

* Azure Key Vault

    Enable `azureWorkloadIdentity + secretProviderclass` with `provider` set to `azure`.

* AWS Secrets Manager

    Enable `awsIRSA + secretProviderclass` with `provider` set to `aws`.

* HashiCorp Vault

    Enable `secretProviderclass` with `provider` set to `vault`.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `enable` | Boolean | Yes | Enable `mx-privatecloud` deployment |
| `nats.server_addr` | string | Yes | The NATS server address, for example, `nats://nats.nats.svc:4222` |

{{< /expandable-table >}}

This chart deploys 4 components (Authenticator, Collector, Interactor, and Interactor-Bridge).

#### NATS Setup

This chart does not install NATS. You must deploy it separately by running the following commands:

```text
helm repo add nats https://nats-io.github.io/k8s/helm/charts/
helm install nats nats/nats --namespace nats --create-namespace
```

### Database Configuration

The following configurations apply to databases.

#### Authenticator Database and Collector Database

The Authenticator and Collector database have the same structure.

{{< expandable-table >}}

| Field | Required | Description |
| --- | --- | --- |
| `authenticator.database.host` | Conditional | Database host name; not required when `secretProviderclass.enable` is set to `true` |
| `authenticator.database.port` | No (default: `5432`) | Database port |
| `authenticator.database.name` | Conditional | Database name; not required when `secretProviderclass.enable` is set to `true` |
| `authenticator.database.user` | Conditional | Database user name; not required when `secretProviderclass.enable` is set to `true` |
| `authenticator.database.password` | Conditional | Database password; not required when using AWS IRSA (`awsIRSA.enable: true`) or Azure Workload Identity (`azureWorkloadIdentity.enable: true`) for IAM-based database authentication |
| `authenticator.database.dbssl` | No | Enables SSL/TLS |
| `authenticator.database.dbca` | Conditional | CA certificate; required if `dbssl` is set to `true` |

{{< /expandable-table >}}

#### RSA Keys and Internal Credentials

{{< expandable-table >}}

| Field | Default | Recommendation |
| --- | --- | --- |
| `rsa.privateKey` | Has a default value | It is recommended to override this value in production |
| `rsa.publicKey` | Has a default value | It is recommended to override this value in production |
| `credentials.authenticator_admin_pass` | Auto-generated | It is recommended to set this value explicitly |
| `credentials.authenticator_standard_pass` | Auto-generated | It is recommended to set this value explicitly |
| `credentials.collector_api_pass` | Auto-generated | It is recommended to set this value explicitly |
| `credentials.interactor_api_pass` | Auto-generated | It is recommended to set this value explicitly |

{{< /expandable-table >}}

##### Generate RSA Keys

```text
openssl genrsa -out private.pem 2048
openssl rsa -in private.pem -pubout -out public.pem
```

#### Example Configurations

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

##### Minimal Setup

```text
mx-privatecloud:
  enable: true
  nats:
    server_addr: "nats://nats.nats.svc:4222"
  authenticator:
    database:
      host: "postgres-auth.example.com"
      name: "authenticator"
      user: "auth_user"
      password: "StrongPassword123"
  collector:
    database:
      host: "postgres-collector.example.com"
      name: "collector"
      user: "collector_user"
      password: "StrongPassword456"
```

##### With AWS IAM Database Authentication (Passwordless)

```text
mx-privatecloud:
  enable: true
  nats:
    server_addr: "nats://nats.nats.svc:4222"
  # Enable AWS IRSA for IAM-based database authentication
  awsIRSA:
    enable: true
    roleArn: "arn:aws:iam::123456789012:role/mx-privatecloud-rds-iam-role"
  # Database passwords not required when using IAM authentication
  authenticator:
    database:
      host: "postgres-auth.region.rds.amazonaws.com"
      name: "authenticator"
      user: "iam_auth_user"
      password: ""  # Empty - IAM authentication used
  collector:
    database:
      host: "postgres-collector.region.rds.amazonaws.com"
      name: "collector"
      user: "iam_collector_user"
      password: ""  # Empty - IAM authe
```

##### With Azure Managed Identity Database Authentication (Passwordless)

```text
mx-privatecloud:
  enable: true
  nats:
    server_addr: "nats://nats.nats.svc:4222"
  # Enable Azure Workload Identity for Managed Identity database authentication
  azureWorkloadIdentity:
    enable: true
    clientID: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
  # Database passwords not required when using Managed Identity
  authenticator:
    database:
      host: "postgres-auth.postgres.database.azure.com"
      name: "authenticator"
      user: "managed_identity_user"
      password: ""  # Empty - Managed Identity authentication used
  collector:
    database:
      host: "postgres-collector.postgres.database.azure.com"
      name: "collector"
      user: "managed_identity_user"
      password: ""  # Empty - Managed Identity authentication used
```

##### With Database SSL

```text
mx-privatecloud:
  enable: true
  nats:
    server_addr: "nats://nats.nats.svc:4222"
  authenticator:
    database:
      host: "postgres-auth.example.com"
      name: "authenticator"
      user: "auth_user"
      password: "StrongPassword123"
      dbssl: true
      dbca: |
        -----BEGIN CERTIFICATE-----
        ...
        -----END CERTIFICATE-----
  collector:
    database:
      host: "postgres-collector.example.com"
      name: "collector"
      user: "collector_user"
      password: "StrongPassword456"
      dbssl: true
      dbca: |
        -----BEGIN CERTIFICATE-----
        ...
        -----END CERTIFICATE-----
```

##### With Azure Key Vault

```text
mx-privatecloud:
  enable: true
  nats:
    server_addr: "nats://nats.default:4222"
  # Azure Workload Identity (REQUIRED for Azure Key Vault)
  azureWorkloadIdentity:
    enable: true
    clientID: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    tenantID: "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy"
  secretProviderclass:
    enable: true
    provider: "azure"
    azureparameters:
      keyvaultName: "my-mx-keyvault"
      # clientID and tenantID inherited from azureWorkloadIdentity
  # Database fields ignored when using Secret Provider
  authenticator:
    database: {host: "", name: "", user: "", password: ""}
  collector:
    database: {host: "", name: "", user: "", password: ""}
```

##### Required Azure Key Vault Secrets

When using Azure Key Vault (with `provider` set to `azure`), you must create the following secrets in your Key Vault:

{{< expandable-table >}}

| Secret Name | Description | Example Value |
| --- | --- | --- |
| `authenticator-db-name` | Authenticator database name | `authenticator` |
| `authenticator-db-host` | Authenticator database host | `postgres.example.com` |
| `authenticator-db-port` | Authenticator database port | `5432` |
| `authenticator-db-user` | Authenticator database username | `auth_user` |
| `authenticator-db-pass` | Authenticator database password | `StrongPassword123` |
| `collector-db-name` | Collector database name | `collector` |
| `collector-db-host` | Collector database host | `postgres.example.com` |
| `collector-db-port` | Collector database port | `5432` |
| `collector-db-user` | Collector database username | `collector_user` |
| `collector-db-pass` | Collector database password | `StrongPassword456` |

{{< /expandable-table >}}

##### With Ingress for External Agents

```text
mx-privatecloud:
  enable: true
  nats:
    server_addr: "nats://nats.default:4222"
  # ... database config ...
  interactor_bridge:
    ingress:
      enable: true
      className: "nginx"
      hostName: "bridge.mendix.example.com"
      certSecret: "bridge-tls-cert"
# Agent connection URL: wss://bridge.mendix.example.com/agent
```

### Maia-appgen

This component provides the Maia AI AppGen service for AI-powered application generation.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `enable` | Boolean | Yes | Enables Maia AppGen deployment |
| `image.name` | string | Yes | Image name, for example, `maia/maia-appgen` when you use `registry.mendix.com` as `global.imageRegistry.url` |
| `image.tag` | string | Yes | Image tag of your Private Mendix Platform release, for example, `0.39.7` for 2.8.3 |
| `image.registry` | string | No | Overrides `global.imageRegistry.url` for this component |
| `env` | array | Yes | Must include the `MXASSIST_COPILOT_MXID3_URL` |
| `ingress` | object | No | `enable`, `className`, `hostName`, and `certSecret` for the Maia AppGen host name |

{{< /expandable-table >}}

#### Environment Variables

##### Required

```text
env:
  - name: MXASSIST_COPILOT_MXID3_URL
    value: "https://pmp.example.com/oidc/"  # REQUIRED - OIDC endpoint
```

##### ServiceAccount

{{< expandable-table >}}

| Field | Type | Must Stay |
| --- | --- | --- |
| `serviceAccount.create` | `true` | Yes - required for RBAC |
| `serviceAccount.name` | `maia-appgen` | No |
| `serviceAccount.automount` | `true` | Yes - needs K8s API access |

{{< /expandable-table >}}

Maia components do not support AWS IRSA or Azure Workload Identity. They read their configuration Secret through Kubernetes RBAC only, and the Helmfile ignores identity settings in `global` or in the component values. The LLM API key is entered in Private Mendix Platform, not in the values file. For more information, see [Maia in Private Mendix Platform](/private-mendix-platform/maia/).

#### Example Configurations

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

##### Basic

```text
maia-appgen:
  enable: true
  image:
    name: "maia/maia-appgen"
    tag: "0.39.7"
  env:
    - name: MXASSIST_COPILOT_MXID3_URL
      value: "https://pmp.example.com/oidc/"
```

##### With Ingress

```text
maia-appgen:
  enable: true
  image:
    name: "maia/maia-appgen"
    tag: "0.39.7"
  env:
    - name: MXASSIST_COPILOT_MXID3_URL
      value: "https://pmp.example.com/oidc/"
  ingress:
    enable: true
    className: "nginx"
    hostName: "maia.example.com"
    certSecret: "maia-tls-secret"
```

### Maia-llm-gateway

The Maia LLM Gateway service is used for routing LLM requests to various AI model providers.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `enable` | Boolean | Yes | Enables Maia LLM Gateway deployment |
| `image.name` | string | Yes | Image name, for example, `maia/maia-llm-gateway` when you use `registry.mendix.com` as `global.imageRegistry.url` |
| `image.tag` | string | Yes | Image tag of your Private Mendix Platform release, for example, `0.15.10` for 2.8.3 |
| `image.registry` | string | No | Overrides `global.imageRegistry.url` for this component |
| `env` | array | Yes | Must include `MXASSIST_COPILOT_MXID3_URL`; optional for `MXASSIST_COPILOT_MXID3_SSL_CA_CERT` |
| `ingress` | object | No | `enable`, `className`, `hostName`, and `certSecret` for the Maia LLM Gateway host name |

{{< /expandable-table >}}

#### Environment Variables

The chart uses a two-tier environment variable system:

* `defaultEnv` - Chart-managed defaults set in `values.yaml`. Do not modify them.
* `env` - User-defined variables (your overrides and required settings).

##### Required

```text
env:
  - name: MXASSIST_COPILOT_MXID3_URL
    value: "https://pmp.example.com/oidc/"  # REQUIRED - OIDC endpoint
```    

##### Optional

```text
env:
  - name: MXASSIST_COPILOT_MXID3_SSL_CA_CERT
    value: |
      -----BEGIN CERTIFICATE-----
      ...
      -----END CERTIFICATE-----  # Optional - Custom CA certificate for MxID3
```

#### ServiceAccount

{{< expandable-table >}}

| Field | Type | Must Stay |
| --- | --- | --- |
| `serviceAccount.create` | `true` | Yes - required for RBAC |
| `serviceAccount.name` | `maia-llm-gateway` | No |
| `serviceAccount.automount` | `true` | Yes - needs K8s API access |

{{< /expandable-table >}}

Maia components do not support AWS IRSA or Azure Workload Identity. They read their configuration Secret through Kubernetes RBAC only, and the Helmfile ignores identity settings in `global` or in the component values. The LLM API key is entered in Private Mendix Platform, not in the values file. For more information, see [Maia in Private Mendix Platform](/private-mendix-platform/maia/).

#### Example Configurations

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

##### Basic

```text
maia-llm-gateway:
  enable: true
  image:
    name: "maia/maia-llm-gateway"
    tag: "0.15.10"
  env:
    - name: MXASSIST_COPILOT_MXID3_URL
      value: "https://pmp.example.com/oidc/"
```

##### With Custom CA Certificate

```text
maia-llm-gateway:
  enable: true
  image:
    name: "maia/maia-llm-gateway"
    tag: "0.15.10"
  env:
    - name: MXASSIST_COPILOT_MXID3_URL
      value: "https://pmp.example.com/oidc/"
    - name: MXASSIST_COPILOT_MXID3_SSL_CA_CERT
      value: |
        -----BEGIN CERTIFICATE-----
        MIIDjjCCAnagAwIBAgIQAzrx5qcRqaC7KGSxHQn65TANBgkqhkiG...
        -----END CERTIFICATE-----
```

##### With Ingress

```text
maia-llm-gateway:
  enable: true
  image:
    name: "maia/maia-llm-gateway"
    tag: "0.15.10"
  env:
    - name: MXASSIST_COPILOT_MXID3_URL
      value: "https://pmp.example.com/oidc/"
  ingress:
    enable: true
    className: "nginx"
    hostName: "llm-gateway.example.com"
    certSecret: "llm-gateway-tls-secret"
```

#### Integration with Mxplatform

When `maia-appgen` or `maia-llm-gateway` is enabled, `mxplatform` automatically configures the following microflow constants. You do not need to configure anything yourself - the integration happens automatically when you enable the component. Because `mxplatform` finds the Maia Secrets by label when it is applied, the Maia components must be installed first. Helmfile applies them in this order.

{{< expandable-table >}}

| Constant | Value | Description |
| --- | --- | --- |
| `Maia.Enable` | `true` | Set when `maia-llm-gateway` or `maia-appgen` is enabled |
| `Maia.Config_Secret_Name` | Secret name | Set when `maia-appgen` is enabled. Auto-discovered through label lookup |
| `Maia.Config_Secret_Namespace` | Namespace | Same as the `mxplatform` namespace |
| `Maia.Appgen_URL` | `https://<hostname>` | Set when the `maia-appgen` Ingress is enabled with a host name |
| `Maia.Config_Secret_Name_LLM_GW` | Secret name | Set when `maia-llm-gateway` is enabled. Auto-discovered through label lookup |
| `Maia.Config_Secret_Namespace_LLM_GW` | Namespace | Same as the `mxplatform` namespace |
| `Maia.LLM_GW_URL` | `https://<hostname>` | Set when the `maia-llm-gateway` Ingress is enabled with a host name |

{{< /expandable-table >}}

After the installation, configure the LLM provider, the models, and the API key on the **Maia** settings page. For more information, see [Configuring a Custom LLM for Maia](/private-mendix-platform/maia/#configuring-a-custom-llm-for-maia).

### Svix-server

The Svix webhooks server is used for event delivery and webhook management.

#### Quick Deployment Scenarios

Refer to the following list for a quick summary of the supported deployment scenarios and the required configuration.

* Basic production

    Set `postgres`, and optionally also `redis` and `useRedis` to `true`.

* Azure Key Vault

    Enable `azureWorkloadIdentity` and `secretProviderclass` with `provider` set to `azure`.

* AWS Secrets Manager

    Enable `awsIRSA` and `secretProviderclass` with `provider` set to `aws`.

* HashiCorp Vault

    Enable `secretProviderclass` with `provider` set to `vault`.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `enable` | Boolean | Yes | Enables svix-server deployment |
| `postgres` | string | Conditional | The PostgreSQL DSN. Required when `secretProviderclass.enable` is set to `false` |
| `secretKey` | string | Recommended | The JWT secret key; auto-generated if empty |

{{< /expandable-table >}}

#### Database and Cache

```text
svix-server:
  enable: true
  postgres: "postgresql://user:pass@host:5432/svix"
  redis: "redis://host:6379/0"  # Optional
  useRedis: false  # Set true to enable Redis
  secretKey: ""  # Leave empty for auto-generation
```

#### Secret Key Management

The JWT secret is managed through `svix-configmap` in the following way:

* If the user provides a `secretKey`, the provided value is used.
* If the `secretKey` is empty and the ConfigMap exists, the existing key is preserved (`upgrade-safe`).
* If the `secretKey` is empty and the ConfigMap does not exist, a 64-character key is auto-generated.

The JWT secret is automatically injected into the `SvixClient.JwtSecret` constant of the `mxplatform`.

#### Example Configurations

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

##### Basic

```text
svix-server:
  enable: true
  postgres: "postgresql://svix:pass@host:5432/svix"
  secretKey: ""  # Auto-generated
```

##### With Redis

```text
svix-server:
  enable: true
  postgres: "postgresql://svix:pass@host:5432/svix"
  redis: "redis://redis-master:6379/0"
  useRedis: true
```

##### With Azure Key Vault {#svix-key-vault}

```text
svix-server:
  enable: true
  # Azure Workload Identity (REQUIRED for Azure Key Vault)
  azureWorkloadIdentity:
    enable: true
    clientID: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    tenantID: "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy"
  secretProviderclass:
    enable: true
    provider: "azure"
    azureparameters:
      keyvaultName: "my-svix-keyvault"
      # clientID and tenantID inherited from azureWorkloadIdentity
  # postgres ignored when using Secret Provider
```

When using Azure Key Vault (with `provider` set to `azure`), you must create the following secrets in your Key Vault:

{{< expandable-table >}}

| Secret Name | Description | Example Value |
| --- | --- | --- |
| `svix-db-dsn` | The PostgreSQL connection string | `postgresql://user:pass@host:5432/svix` |
| `svix-redis-dsn` | The Redis connection string (optional, used when `useRedis` is set to `true`) | `redis://host:6379/0` |

{{< /expandable-table >}}

### Mxplatform

The `mxplatform` component is used for Mendix application platform deployment.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `enable` | Boolean | Yes | Enables `mxplatform` deployment |
| `name` | string | No (default: `mxplatform`) | The name of the MendixApp CR and ServiceAccount, if created |
| `useStoragePlanwithIRSA` | Boolean | No (default: `false`) | Set to `true` when a storage plan with workload identity creates the ServiceAccount. Leave `false` when the secret store is enabled, so the chart creates the ServiceAccount |

{{< /expandable-table >}}

#### PCLM Integration (Required)

{{< expandable-table >}}

| Field | Required | Description |
| --- | --- | --- |
| `pclm.serviceUrl` | Yes | PCLM service endpoint |
| `pclm.username` | Conditional | The PCLM username; not required when `secretProviderclass.enable` is set to `true` (for credentials injected from a secret manager) |
| `pclm.password` | Conditional | The PCLM password; not required when `secretProviderclass.enable` is set to `true` (for credentials injected from a secret manager) |

{{< /expandable-table >}}

#### Spec Configuration

{{< expandable-table >}}

| Field | Required | Description |
| --- | --- | --- |
| `spec.appURL` | Yes | A public domain for the app |
| `spec.sourceURL` | Yes | The OCI image path in the following format: `oci-image://<registry>/<image>:<tag>` |
| `spec.database.servicePlan` | Conditional | The database service plan name. Required when the secret store is off. Optional when the secret store is on. Leave it unset to create the database yourself and store its settings in the secret store. A plan name makes the operator create the database |
| `spec.storage.servicePlan` | Conditional | The storage service plan name. Required when the secret store is off. Optional when the secret store is on. Leave it unset to create the file storage yourself and store its settings in the secret store. A plan name makes the operator create the file storage |
| `spec.runtime.mxAdminPassword` | Conditional | The MxAdmin password. Leave empty when `secretProviderclass.enable` is `true`. The app reads `mx-admin-password` from the secret store |

{{< /expandable-table >}}

#### Secret Store

The `secretProviderclass.database.passwordless` and `secretProviderclass.create` properties are available starting from Private Mendix Platform 2.8.2. They are not included in the `mxplatform` charts shipped with 2.8.0 and 2.8.1. For more information, see [Enabling the Secret Store](/private-mendix-platform/helmfile-installation/#enable-secret-store).

{{< expandable-table >}}

| Field | Required | Description |
| --- | --- | --- |
| `secretProviderclass.database.passwordless` | Conditional | Available starting from Private Mendix Platform 2.8.2. Set to `true` to leave `database-password` out of the SecretProviderClass. The database is accessed with the pod identity. Requires `azureWorkloadIdentity.enable` or `awsIRSA.enable`, no database plan, and `secretProviderclass.create` left at `true` |
| `secretProviderclass.create` | No (default: `true`) | Available starting from Private Mendix Platform 2.8.2. Set to `false` to supply your own SecretProviderClass, for example to add app constants such as `Encryption.EncryptionKey`. The chart still sets `allowOverrideSecretsWithSecretStoreCSIDriver`. See [Overriding App Constants](/private-mendix-platform/helmfile-installation/#override-constants) |
| `secretProviderclass.azureparameters.useManagedIdentityForBlob` | No (default: `false`) | Set to `true` when Azure Blob Storage uses the workload identity. The chart then omits `storage-azure-account-name` and `storage-azure-account-key` |

{{< /expandable-table >}}

#### Automatic Integration Detection

`Mxplatform` automatically integrates with enabled components. You only need to enable or disable components. Do not configure integration flags manually.

{{< expandable-table >}}

| Auto-detected Flag | When Used | Purpose |
| --- | --- | --- |
| `privatecloudEnabled` | Set when `mx-privatecloud.enable` is set to `true` | Connects to Private Cloud services |
| `maiaEnabled` | Set when `maia-appgen.enable` is set to `true` | Enables the Maia AI assistant |
| `maiaLlmEnabled` | Set when `maia-llm-gateway.enable` is set to `true` | Enables the Maia LLM Gateway |
| `svixEnabled` | Set when `svix-server.enable` is set to `true` | Enables webhook delivery |
| `kubeAgentEnabled` | Set when `mxplatform-kube-agent.enable` is set to `true` | Enables build agent |

{{< /expandable-table >}}

#### Example Configurations

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

##### Basic

```text
mxplatform:
  enable: true
  pclm:
    serviceUrl: "http://mx-privatecloud-license-manager"
    username: "administrator"
    password: "PCLMPassword"
  spec:
    appURL: "app.example.com"
    sourceURL: "oci-image://registry/app:1.0"
    database:
      servicePlan: "production-db"
    storage:
      servicePlan: "production-storage"
    resources:
      limits:
        cpu: 2000m
        memory: 4096Mi
      requests:
        cpu: 1000m
        memory: 2048Mi
    runtime:
      applicationRootUrl: "https://app.example.com"
      mxAdminPassword: "AdminPassword"
      dtapMode: "P"
```

##### With Secret Provider {#secret-provider-key}

```text
mxplatform:
  enable: true
  useStoragePlanwithIRSA: false
  azureWorkloadIdentity:
    enable: true
    clientID: "<client-id>"
    tenantID: "<tenant-id>"
  pclm:
    serviceUrl: "http://mx-privatecloud-license-manager"
  secretProviderclass:
    enable: true
    provider: "azure"
    database:
      passwordless: true
    azureparameters:
      keyvaultName: "my-keyvault"
      useManagedIdentityForBlob: true
  spec:
    appURL: "app.example.com"
    sourceURL: "oci-image://registry/app:1.0"
```

The secret store can be used with a database plan or a storage plan. The operator creates a resource that has a plan. When the plan is left unset, the operator does not create the database, the file container, or the identity. You create them, and the role assignments, before installation. The procedure is in [Using a Secret Store for the Platform App](/private-mendix-platform/helmfile-installation/#disable-provisioners).

When `provider` is set to `azure`, create the following secrets in Key Vault. The chart's SecretProviderClass requests each key in the **When required** column. A missing key causes the volume mount to fail.
 
{{< expandable-table >}}

| Secret Name | Description | Example Value | When Required |
| --- | --- | --- | --- |
| `mx-admin-password` | MxAdmin password | A password of 12 or more characters, with uppercase, lowercase, a digit, and a symbol | Always |
| `pclm-admin-username` | License-manager administrator username. Mounted as the constant `Common.PCLM_USERNAME` | `administrator` | Always |
| `pclm-admin-password` | License-manager administrator password. Mounted as the constant `Common.PCLM_PASSWORD` | The password that administrator was created with | Always |
| `database-type` | Database type | `PostgreSQL` | Secret store enabled |
| `database-host` | Database host and port | `postgres.example.com:5432` | Secret store enabled |
| `database-name` | Database name | `mxplatform` | Secret store enabled |
| `database-username` | Database user. For passwordless Azure PostgreSQL this is the role bound to the app identity | `mxplatform` | Secret store enabled |
| `database-password` | Database password | A password | Secret store enabled and `secretProviderclass.database.passwordless` is `false`. Do not create this secret when `passwordless` is `true`. Key Vault rejects an empty value, and any value you store is used instead of an Entra token |
| `database-jdbc-url` | JDBC connection URL | `jdbc:postgresql://postgres.example.com:5432/mxplatform?sslmode=require` | Secret store enabled |
| `storage-service-name` | Storage service name. Use `com.mendix.storage.azure` for Azure Blob Storage | `com.mendix.storage.azure` | Secret store enabled |
| `storage-azure-container` | Blob container for the app's own files | `mxplatform-files` | Secret store enabled |
| `storage-azure-blob-endpoint` | Blob endpoint | `https://mystorageaccount.blob.core.windows.net/` | Secret store enabled |
| `storage-azure-use-default-azure-credential` | Use the workload identity for blob access | `true` | Secret store enabled. Set `true` when `useManagedIdentityForBlob` is `true`, and `false` when you store an account key |
| `storage-perform-delete` | Delete blobs when the app deletes the file | `true` | Secret store enabled |
| `storage-use-ca-certificates` | Use the app trust store for the storage endpoint | `true` | Secret store enabled |
| `storage-azure-use-https` | Use HTTPS for blob access | `true` | Secret store enabled |
| `storage-azure-account-name` | Storage account name | `mystorageaccount` | Secret store enabled and `useManagedIdentityForBlob` is `false` |
| `storage-azure-account-key` | Storage account key | `<account-key>` | Secret store enabled and `useManagedIdentityForBlob` is `false` |

{{< /expandable-table >}}

For S3 and for HashiCorp Vault, use the same database and admin keys. The S3 storage keys are listed in [SecretProviderClass Keys](/developerportal/deploy/secret-store-credentials/#keys).

##### App Constants

To override an app constant, mount an object named `mx-const-<Module.Constant>`. The chart's SecretProviderClass does not list extra constants. Starting from Private Mendix Platform 2.8.2, set `secretProviderclass.create` to `false` and add the object on a SecretProviderClass you maintain. Azure Key Vault names cannot contain a period or an underscore, so the vault name uses hyphens and `objectAlias` keeps the constant name. For `Encryption.EncryptionKey` the vault name is `encryption-key` and the alias is `mx-const-Encryption.EncryptionKey`. Runtime custom settings use `mx-runtime-<setting>`. The steps and a full object are in [Overriding App Constants](/private-mendix-platform/helmfile-installation/#override-constants).
 
### Mxplatform-kube-agent

Mxplatform-kube-agent is the Build agent for `mxplatform` app deployments.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required |
| --- | --- | --- |
| `enable` | Boolean | Yes |
| `namespace` | string | Yes |
| `config.buildUser` | string | No (default: `pmpbuilder`) |
| `config.buildPassword` | string | No (auto-generated) |

{{< /expandable-table >}}

##### Example

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

```text
mxplatform-kube-agent:
  enable: true
  namespace: "build-agents"
```

### Mx-private-document-generation

Mx-private-document-generation is the PDF document generation service.

The wervice URL for Mendix apps is `http://document-generation.<namespace>:8085`.

#### Basic Configuration

{{< expandable-table >}}

| Field | Type | Required |
| --- | --- | --- |
| `enable` | Boolean | Yes |
| `namespace` | string | Yes |

{{< /expandable-table >}}

##### Example

{{% alert color="warning" %}}
The code samples are intended to show the range of available options. No rights can be derived from them, as they are presented as examples only, and may require significant adaptation to work in your own environment. It is your responsibility to interpret and adjust them to fit real-world scenarios.
{{% /alert %}}

```text
mx-private-document-generation:
  enable: true
  namespace: "document-generation"
  image:
    registry: "registry.mendix.com"
    name: "docgen/document-generation-service"
    tag: "2.0.0"
```
