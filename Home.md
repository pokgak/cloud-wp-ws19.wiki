<p align="center"> 
<img src="https://github.com/pokgak/cloud-wp-ws19/blob/master/clouddrop_logo_400x200.png">
</p>

## Cloud Anbieter

* Google Cloud
* Microsoft Azure

## Servicekomponenten

* Runtime Komponente: Managed Kubernetes
  - built-in server-side service discovery
  - easy deployment of services
  - local deployment for testing/running in CI/CD
* IAM Komponente:
  - Use managed IAM service
    - GCP IAM
  - [OpenAM](https://github.com/OpenIdentityPlatform/OpenAM)
  - TODO
* Storage Komponente:
  - Azure Storage
  - GCP Cloud Storage

## Architektur
![architecture](https://user-images.githubusercontent.com/35668340/66206886-a9919100-e6b1-11e9-84b2-02c8ecbba908.png)

* Microservice Pattern
* [API Gateway](https://microservices.io/patterns/apigateway.html)
* Access Token (e.g. JWT)
* Testing using [Spring Cloud Contract](https://cloud.spring.io/spring-cloud-contract/reference/html/getting-started.html#getting-started)