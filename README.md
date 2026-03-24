# Java Client Libraries for Nutanix APIs

This project contains steps for installing and using Java Client Libraries for Nutanix APIs grouped together by their namespace. Clients are currently available for the following namespaces.

| Namespace | Description | Package Version |
|-----------|-------------|-----------------|
| vmm | Manage the life-cycle of virtual machines hosted on Nutanix clusters. | 4.2.2 |
| prism | Manage Tasks, Category Associations, Alerts, Alert policies, Events and Audits. | 4.3.1 |
| clustermgmt | Manage Hosts, Clusters, and other Nutanix infrastructure. | 4.2.2 |
| aiops | Manage Nutanix infrastructure using Analysis, Reporting, Capacity Planning, What if Analysis, VM Rightsizing, Troubleshooting, App Discovery, Broad Observability, and Ops Automation through Playbooks. | 4.2.2-beta-1 |
| iam | Manage User Identity and Access. | 4.1.2-beta-2 |
| networking | Manage networking configuration on Nutanix clusters, including AHV and advanced networking. | 4.3.1 |
| dataprotection | Business Continuity with full spectrum of Disaster Recovery and Backup solutions. | 4.3.1 |
| datapolicies | Manage Data Policy configuration. | 4.2.2 |
| microseg | Manage Network Security Policy configuration of Nutanix clusters. | 4.2.2 |
| monitoring | Manage Alerts, Alert policies, Events and Audits. | 4.2.2 |
| volumes | Configure volumes. | 4.2.2 |
| licensing | Manage licenses for clusters and Prism Central. | 4.3.2 |
| lifecycle | Manage Infrastructure, Software and Firmware Upgrades. | 4.2.2 |
| security | Manage security features, such as encryption, certificates, or platform hardening. | 4.1.2 |
| multidomain | Manage all Nutanix services running on the Nutanix Cloud Platform (NCP). | 4.3.1 |
| objects | Manage Petabytes of Unstructured and Machine-generated data using a software-defined Object Store Service. | 4.0.3 |
| opsmgmt | Manage NCM Operation Base Platform. | 4.0.4 |
| files | Manage virtual file servers, create and configure shares for client access, protect them using DR and sync policies. | 4.0.1 |
| lcm | Manage Infrastructure, Software and Firmware Upgrades. | 4.0.1-alpha-1 |
| storage | Manage Volume Groups and Storage Containers hosted on Nutanix clusters. | 4.0.2-alpha-3 |

# Project Structure

Project contains a top level directory corresponding to each namespace as listed above. Each namespace directory contains a README with instructions for getting started with that client.


## Getting Started

The libraries are distributed on [Maven Central](https://central.sonatype.com/namespace/com.nutanix.api). In order to add it as a dependency, please do the following:

#### Using Maven

In order to use the vmm java client

```xml
<dependency>
  <groupId>com.nutanix.api</groupId>
  <artifactId>vmm-java-client</artifactId>
  <version>4.2.2</version>
</dependency>
```

and to use the prism client

```xml
<dependency>
  <groupId>com.nutanix.api</groupId>
  <artifactId>prism-java-client</artifactId>
  <version>4.3.1</version>
</dependency>
```

and so on...

#### Using Gradle

In order to use the vmm java client

```groovy
dependencies {
    implementation("com.nutanix.api:vmm-java-client:4.2.2")
}
```

and to use the prism client

```groovy
dependencies {
    implementation("com.nutanix.api:prism-java-client:4.3.1")
}
```

and so on...

and consume them as:

```java
import com.nutanix.vmm.java.client.ApiClient;

public class Sample {
  public void configureClient() {
    ApiClient client = new ApiClient();
    client.setHost("10.19.50.27"); // IPv4/IPv6 address or FQDN of the cluster
    client.setPort(9440); // Port to which to connect to
    client.setUsername("admin"); // UserName to connect to the cluster
    client.setPassword("password"); // Password to connect to the cluster
  }
}
```

For detailed instructions on installing individual clients, please refer to the README documentation for the respective clients in the namespace directories.


## Status

These are auto generated Java clients generated from Open API v3.0 yaml specification documents. Due to the auto-generated nature of these clients, they may contain breaking changes from one release to the next.

## API Reference

These clients have a full set of [API Reference Documentation](https://developers.nutanix.com/). This documentation is auto-generated, and the location may change.

## License

This library is licensed under Nutanix proprietary license. Full license text is available in [LICENSE](https://developers.nutanix.com/license).

## Contact us

In case of issues please reach out to us at the [mailing list](mailto:sdk@nutanix.com).
