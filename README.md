# Java SDKs for Nutanix APIs
Staging Area for Java SDKs of Nutanix APIs to be published externally

# Versions
| Namespace    | Description                                  | Package Name            | Version          |
|--------------|----------------------------------------------|-------------------------|------------------|
| vmm          | Virtual Machine Management                   | vmm-java-client         | 4.0.1-alpha-1    |
| prism        | Tasks and Monitoring                         | prism-java-client       | 4.0.1-alpha-1    |
| clustermgmt  | Infra Management                             | clustermgmt-java-client | 4.0.1-alpha-1    |
| aiops        | Alerts and Resources                         | aiops-java-client       | 4.0.1-alpha-1    |
| storage      | Storage Containers                           | storage-java-client     | 4.0.1-alpha-2    |
| iam          | Identity and Access Management               | iam-java-client         | 4.0.1-alpha-1    |

# Publishing process
1. Edit the pom.xml to change the url attribute from

```xml
<url>https://github.com/nutanix-core/ntnx-api-java-sdk-external/blob/main/vmm/README.md</url>
to
<url>https://github.com/nutanix/ntnx-api-java-clients/blob/main/vmm/README.md</url>
```


## Architecture

![image (1)](https://user-images.githubusercontent.com/50940815/174028904-fb7c5869-c033-4d19-a101-25388f9d09aa.png)

## Architecture



```diff
- SDK packages are uploaded through an automated pipeline. No manual changes must be made.
```
Click [here](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages) for more info about github packages.

#### Contact List
 1. [Sujeet Mishra(Staging Publishing)](mailto:sujeet.mishra@nutanix.com)
 2. [Athar Ejaz(Staging Publishing)](mailto:athar.ejaz@nutanix.com)
 3. [Gagan Singh(Staging Publishing)](mailto:gagan.singh@nutanix.com)
 4. [Owen Richter(External Publishing)](mailto:owen.richter@nutanix.com)
