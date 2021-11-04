Welcome to the DE4A Connector NG Wiki!

This Wiki should provide you with all the information you need to build, run and operate the **DE4A Connector NG** which is an implementation on toop of the TOOP Connector.

It includes [phase4](https://github.com/phax/phase4) as the AS4 gateway for sending and receiving messages but also supports Holodeck as an external AS4 Gateway (using the TOOP setup).

The thing is just called "Connector" in the rest of the documentation.

See the sidebar on the right, and pick your point of interest.

## Goals and non-goals

The goals of the Connector are as follows:
* Encapsulate the calls of common interfaces
* Be able to send and receive any kind of payload, for any kind of transmission pattern (IM, USI, ...)
* Provide a solution that can be used in DE4A and later in the context of SDG as well
* Be technically integrable in as many ways as possible
* Be technically compatible with the WP5 DE4A Connector (where necessary)
* Provide support for alternative AS4 gateways

The following are non-goals of the Connector:
* Provide a one-size fits all solution for all DE4A pilots - the specific workflow orchestrations are out of scope of this project
