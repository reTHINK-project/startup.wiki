In this page are introduced the most significant concepts used in the reTHINK project.

**Hyperties** - software modules that are maintained by service providers' catalogues, hence can be accepted as trusted software that is well maintained and secure.

**Microservices** - a particular way of designing software applications as suites of independently deployable services ("Microservice Architecture"). While there is no precise definition of this architectural style, there are certain common characteristics around organization around business capability, automated deployment, intelligence in the endpoints, and decentralized control of languages and data.

**Messaging Framework** - is designed on top of a Resource Oriented Messaging model that supports publish/subscribe as well as request/response messaging patterns. Messages are used to perform CRUD operations on resources handled by communication endpoints. In addition, Subscribe operations on resources are also supported in order to be notified on any change performed to such resource.

**Data Synchronisation: Reporter - Observer Model** - how Hyperties cooperate with each other. The Reporter - Observer communication pattern enables semantic interoperability between Services without having to standardize Service APIs.

**Protocol on-the-fly (Protofly)** - provides transport interoperability without requiring the standardization of messaging protocols.
Protocol on-the-fly leverages the code on-demand support by Web runtimes (eg Javascript), to dynamically select, load and instantiate the most appropriate protocol stack during run-time. Such characteristic enables protocols to be selected at run-time and not at design time, enabling protocol interoperability among distributed services, promoting loosely coupled service architectures, optimising resources spent by avoiding the need to have Protocol Gateways in service's middleware as well as minimising standardisation efforts.

**Protostub** - The implementation of the protocol stack, e.g. in a javascript file, that is dynamically loaded from the Service Provider and instantiated at run-time.

#

**References**

* Microservices - https://martinfowler.com/articles/microservices.html

* Distributed Communications Networks - http://www.rand.org/pubs/research_memoranda/RM3420.html


**Articles**

* Walled gardens look rosy for Facebook, Apple – and would-be censors - https://www.theguardian.com/technology/2012/apr/17/walled-gardens-facebook-apple-censors

* A decentralized web would give power back to the people online - https://techcrunch.com/2016/10/09/a-decentralized-web-would-give-power-back-to-the-people-online/