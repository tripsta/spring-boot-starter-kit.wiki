# Actuator

## Overview
Actuator provides a set of endpoints which can be used to retrieve information concerning the running application. 

## Access
The actuator pages reside under `/admin`. Admin rights are required in order to access these pages.

## Endpoints
Indicatively, a few endpoints are the following: 

* `/admin/health`: Shows application health information (when the application is secure, a simple ‘status’ when accessed over an unauthenticated connection or full message details when authenticated).
* `/admin/mappings`: Displays a collated list of all `@RequestMapping` paths.

A full list of the available endpoints may be found [here] (http://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-endpoints.html)

# JMX

## Overview
JMX provides auditing, health and metrics gathering.

## Access
Java VisualVM may be accessed by executing `jvisualvm` in a terminal.

## VisualVM
VisualVM, among other, provides the following functionality (accessed by the synonymous tab):

* **Overview**
Generic information such as the PID, the Java version being used, the main class, the host, the JVM arguments, the system properties and more is provided.

* **Monitor**
Graphs visualiing CPU usage, GC activity, Heap space used, loaded classes and threads are provided.

* **Threads**
All the running threads are visualized in a view which provides their name, their state (e.g. `Running, Sleeping` etc) and the over time they are live.

* **Sampler**
The functionality for sampling live CPU and memory stats is exposed. 