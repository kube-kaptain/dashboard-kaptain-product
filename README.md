# Dashboard Kaptain Product

The Kaptain dashboard system in a product. Db, schema, api and standalone UI.


## What Is in It

| Content                                                                                            | What it brings                              |
|----------------------------------------------------------------------------------------------------|---------------------------------------------|
| [dashboard-kaptain-db](https://github.com/kube-kaptain/dashboard-kaptain-db)                       | Postgres, as a StatefulSet                  |
| [dashboard-kaptain-db-schema](https://github.com/kube-kaptain/dashboard-kaptain-db-schema)         | The Jobs that apply the schema              |
| [dashboard-kaptain-api](https://github.com/kube-kaptain/dashboard-kaptain-api)                     | The api, and its routes: `/api` and ingest  |
| [dashboard-kaptain-ui-standalone](https://github.com/kube-kaptain/dashboard-kaptain-ui-standalone) | The site, and its route: `/`                |

The product has no manifests of its own. It sets one default, below.

The agent is not in this product. It goes in each environment that is to be
shown: see
[dashboard-kaptain-agent](https://github.com/kube-kaptain/dashboard-kaptain-agent).

Sign-in is not in it either. For Envoy Gateway and OpenID Connect, deploy
[dashboard-kaptain-envoy-gateway-oidc](https://github.com/kube-kaptain/dashboard-kaptain-envoy-gateway-oidc)
beside it.


## Secrets

| Token                                       | Description                                                |
|---------------------------------------------|------------------------------------------------------------|
| `DashboardKaptainApi/AgentTokenDigests`     | Each environment and the SHA-256 of its agent's token      |
| `DashboardKaptainDbSchema/DatabaseUser`     | The name of the database user that makes schema changes    |
| `DashboardKaptainDbSchema/DatabasePassword` | Its password                                               |
| `DashboardKaptainApi/DatabaseUser`          | The name of the database user the api reads and writes as  |
| `DashboardKaptainApi/DatabasePassword`      | Its password                                               |


## Configuration

| Token                                     | Default                      | Description                                  |
|-------------------------------------------|------------------------------|----------------------------------------------|
| `DashboardKaptainCommon/Hostname`         | No default, **required**     | The host name the dashboard is at            |
| `DashboardKaptainCommon/GatewayNamespace` | No default, **required**     | The namespace of the Gateway to attach to    |
| `DashboardKaptainCommon/GatewayName`      | `vendor-envoy-gateway-proxy` | That Gateway's name                          |
| `DashboardKaptainApi/Config`              | No default, **required**     | The api's config, as JSON on one line        |
| `DashboardKaptainDb/StorageClassName`     | No default, **required**     | The storage class of the database's volume   |

The Gateway's name has a default only here: the api and the standalone UI,
deployed on their own, require it. Every other setting and its default is in
the repo of the content it belongs to.
