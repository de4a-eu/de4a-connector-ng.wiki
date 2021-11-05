## Running the Connector

To be described

## Integration

There are different ways how to integrate the Connector into your environment.
The main way to do it is, to integrate the Connector into your Java application that uses Servlet technology (required for AS4). Depending on your application needs you can either 
* Integrate `dcng-core` if you are building an application that does not require an external HTTP interface
* Integrate `dcng-web-api` if you are building a Servlet-based JEE application and you want to use the external HTTP interfaces but don't want to use the pre-build web application
No matter what you choose, you need to pick an AS4 Gateway implementation. Without the AS4 Gateway, the Connector will not work.

Alternatively you may choose one of the prebuilt web applications (WARs) as your implementation. But this limits your choice of the supported patterns as well as of the AS4 Gateway.
