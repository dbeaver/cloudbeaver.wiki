<!-- frontmatter client=Web description="Try CloudBeaver Enterprise with the demo server at demo.cloudbeaver.io. Explore pre-configured databases—no installation needed." -->
<!-- META products: [CE, EE, AWS] -->
<!-- START doctoc -->
#### Table of contents
- [Demo server](#demo-server)
- [Custom Connections](#custom-connections)
- [Security](#security)
<!-- END doctoc -->


CloudBeaver's demo server offers a comprehensive preview of the functionalities available in CloudBeaver Enterprise.
This initial experience allows you to explore the software using pre-configured databases.

## Demo server

Access the demo server at [https://demo.cloudbeaver.io](https://demo.cloudbeaver.io). The server comes pre-installed
with the following databases:

- MariaDB
- MongoDB
- PostgreSQL
- SQLite

## Custom Connections

The CloudBeaver Enterprise demo server doesn’t support creating custom connections. To connect CloudBeaver to your
databases, install CloudBeaver in your infrastructure. Deploy your own server instance to enable custom connection
features using one of these methods:

- [Deploy from a Docker image](CloudBeaver-Enterprise-deployment-from-docker-image)
- [Use AWS AMI deployment](CloudBeaver-Enterprise-deployment-in-AWS)
- [Deploy in Google Cloud](CloudBeaver-Enterprise-deployment-in-Google-Cloud)
- [Deploy on Microsoft Azure](CloudBeaver-Enterprise-deployment-in-Microsoft-Azure)

> **Note**: An Enterprise license is required to deploy a custom server instance. For more details,
> see [CloudBeaver licensing](How-to-Import-License).

## Security

The demo server is not focused on security measures and contains no sensitive data. It operates in a completely isolated
environment. If you identify any security vulnerabilities, please report them through
our [GitHub issues page](https://github.com/dbeaver/cloudbeaver/issues).