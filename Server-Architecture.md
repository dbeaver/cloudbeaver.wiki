<!-- META products: [CE, EE, AWS, TE] -->
<!-- START doctoc -->
#### Table of contents
- [Overview](#overview)
- [Libraries](#libraries)
- [Supported databases](#supported-databases)
<!-- END doctoc -->


## Overview

The CloudBeaver server is a Java application. It is based on the OSGI framework and utilizes several Eclipse bundles.

> **Important:** CloudBeaver includes OpenJDK, which is an open-source version of Java. This means you do not need to
purchase a separate Java license to use CloudBeaver.

Back-end parts depend on [DBeaver](https://github.com/dbeaver/dbeaver). 

DBeaver is a multiplatform desktop application. It is also based on OSGI/Eclipse.  
CloudBeaver uses a "headless" part of it - everything related to database connectivity and project management.

> **Tip:** For information on building and deploying, see [Build and Deploy](Build-and-deploy).

## Libraries

- [Equinox](https://www.eclipse.org/equinox/) as OSGi container.
- [Eclipse Platform](https://www.eclipse.org/eclipse/) for virtual file system and plugin management.
- [Jetty](https://www.eclipse.org/jetty/) as a web server.
- [Java GraphQL](https://github.com/graphql-java/graphql-java) as a front-end communication API. 
- [DBeaver](https://github.com/dbeaver/dbeaver) as database management platform.
- Various 3rd party bundles with database drivers

## Supported databases

In the CloudBeaver Community we support only free and open-source databases. For more information,
see [Supported databases](Supported-databases#supported-databases)