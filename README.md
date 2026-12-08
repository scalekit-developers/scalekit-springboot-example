<p align="left">
  <a href="https://scalekit.com" target="_blank" rel="noopener noreferrer">
    <picture>
      <img src="https://cdn.scalekit.cloud/v1/scalekit-logo-dark.svg" height="64">
    </picture>
  </a>
  <br/>
</p>

# Scalekit Spring Boot Example

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.5+-green?style=flat-square&logo=spring)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-11+-orange?style=flat-square&logo=java)](https://www.oracle.com/java/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A comprehensive Spring Boot application demonstrating <a href="https://scalekit.com" target="_blank" rel="noopener noreferrer">Scalekit</a>'s enterprise authentication integration. This example shows how to implement SSO authentication flows in a Java/Spring Boot application.

Scalekit provides auth and actions on behalf of users, with 600+ connectors and 35,000+ tools.

## 🚀 What This Demo Shows

- **Enterprise SSO**: SAML and OIDC authentication flows using Scalekit
- **Spring Boot Integration**: Modern Java web application patterns
- **Maven Build System**: Standard Java dependency management
- **Session Handling**: Secure user session management
- **RESTful APIs**: Clean API endpoints for authentication
- **Frontend Integration**: React UI components for user interface

## Running The App

To get a local copy up and running follow these simple steps.

```
# Clone this repo with the React UI submodule
git clone --recurse-submodules https://github.com/scalekit-developers/scalekit-springboot-example.git
cd scalekit-springboot-example
```


 - Get you ```env_url```, ```client_id``` and ```client_secret``` from the Scalekit dashboard.
 - update the [application.properties](https://github.com/scalekit-developers/scalekit-springboot-example/blob/main/src/main/resources/application.properties) file with your credentials
```
scalekit.client.id=client_id
scalekit.client.secret=client_secret
scalekit.environment.url=env_url
```

 - mvn clean install to install all dependencies
``mvn clean install``
 - ``mvn spring-boot:run`` to start the application
- App will start on port 8080



### Running Sample UI
The spring boot app runs as standalone app. To run the sample UI, follow the steps below:

- Navigate to the web directory
- Run ``npm install`` to install all dependencies
- Run ``npm start`` to start the app
- Open [http://localhost:3000](http://localhost:3000) to view it in the browser.
- Use your sample connections, organizations and users to test the app
