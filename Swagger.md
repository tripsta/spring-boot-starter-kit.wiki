# Overview

Swagger is integrated in the application to provide auto generated, live documentation of the provided API.

# Documentation

The produced API documentation is exposed on http://localhost:8080/swagger-ui.html
Currently, anyone can access it. This is left intentionally like this. In case it is required that this page should be accessed only by authenticated and authorized users, it can be configured at `SecurityConfiguration.java`.

# Available endpoints

* `/swagger-ui.html`
* `/v2/api-docs`
* `/swagger-resources/configuration/ui`
* `/swagger-resources/configuration/security`
* `/swagger-resources`