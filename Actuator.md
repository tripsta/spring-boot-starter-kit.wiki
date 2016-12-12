## Overview
Actuator provides a set of endpoints which can be used to retrieve information concerning the running application. 

## Access
The actuator pages reside under `/admin`. Admin rights are required in order to access these pages.

## Endpoints
Indicatively, a few endpoints are the following: 

* `/admin/health`: Shows application health information (when the application is secure, a simple ‘status’ when accessed over an unauthenticated connection or full message details when authenticated).
* `/admin/mappings`: Displays a collated list of all `@RequestMapping` paths.

A full list of the available endpoints may be found [here] (http://docs.spring.io/spring-boot/docs/current/reference/html/production-ready-endpoints.html)