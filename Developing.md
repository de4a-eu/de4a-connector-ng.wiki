## Prerequisites

* Java 1.8 or higher
* Apache Maven 3.6 or higher as build tool

## Structure

The Connector is structured in the following sub-modules:

* `dcng-api` - contains all generic interfaces for the message exchange etc. This project may be included as a dependency when programming against the Connector.
* `dcng-core` - contains the main implementation logic, the configuration, the SMP lookup etc. This module can be integrated into other applications to have the full functionality in a Java API. It does not contain the AS4 gateway.
* `dcng-phase4` (since 0.2.0) - contains support for the phase4 AS4 Gateway
* `dcng-holodeck` (since 0.2.0) - contains support for the Holodeck AS4 Gateway
* `dcng-web-api` - contains the web integration of the core components (REST APIs), but only as a solution to be integrated (library) and not self-contained. This may be used to provide alternative implementations in another web application. Compared to `dcng-core` it offers an HTTP API.
* `dcng-webapp-phase4-it1-im` - is a standalone **demo** web application (WAR) to be deployed in a Java JEE application server like Tomcat or Jetty, based on the `dcng-web-api` and `dcng-phase4` projects. It may also serve as the demo for Docker images. This is the specific solution for Iteration 1 for the intermediation pattern (IM) using the phase4 AS4 Gateway.

### Maven coordinates

Please use the following Maven coordinates to include the Connector in your application, replacing `x.y.z` with the real version:

```xml
  <dependencies>
      ...
    <dependency>
      <groupId>com.helger.dcng</groupId>
      <artifactId>dcng-web-api</artifactId>
      <version>x.y.z</version>
    </dependency>
  </dependencies>  
```

## Dependencies

This lists the major dependencies for the Connector specific dependent libraries.

* [phax/peppol-commons](https://github.com/phax/peppol-commons) is used for the consistent identifier handling as well as for the SMP client, required for the dynamic discovery
* [phax/ph-regrep](https://github.com/phax/ph-regrep) is used to create the RegRep representation
* [phax/phase4](https://github.com/phax/phase4) is used as the built-in AS4 gateway for sending and receiving messages, based on the [CEF AS4](https://ec.europa.eu/cefdigital/wiki/display/CEFDIGITAL/eDelivery+AS4+-+1.15) profile
* [de4a-wp5/de4a-commons](https://github.com/de4a-wp5/de4a-commons) is used for the data model and the Kafka integration

## Security

A SonarQube report can be found at https://sonarcloud.io/summary/overall?id=com.helger.dcng%3Adcng-parent-pom
