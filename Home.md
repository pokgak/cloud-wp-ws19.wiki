## Cloud Anbieter

* Google Cloud
* Microsoft Azure

## Servicekomponenten

* Runtime Komponente: Managed Kubernetes
  - built-in server-side service discovery
  - easy deployment of services
* IAM Komponente:
  - Use managed IAM service
    - GCP IAM
  - Self-hosted access management solution: [OpenAM](https://github.com/OpenIdentityPlatform/OpenAM)
* Storage Komponente:
  - Azure Storage
  - GCP Cloud Storage

## Architektur
![](https://github.com/pokgak/cloud-wp-ws19/issues/2#issuecomment-538372728)
* Microservice Pattern
* [API Gateway](https://microservices.io/patterns/apigateway.html)
* Access Token (e.g. JWT)
* Testing using [Spring Cloud Contract](https://cloud.spring.io/spring-cloud-contract/reference/html/getting-started.html#getting-started)