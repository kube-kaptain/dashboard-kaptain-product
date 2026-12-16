# Dashboard Kaptain Product

The Kaptain dashboard system in a product. Db, schema, api and standalone UI.


## What Is in It

| Content                                                                                           | What it brings                         |
|---------------------------------------------------------------------------------------------------|----------------------------------------|
| [dashboard-kaptain-db](https://github.com/kube-kaptain/dashboard-kaptain-db)                       | Postgres, as a StatefulSet             |
| [dashboard-kaptain-db-schema](https://github.com/kube-kaptain/dashboard-kaptain-db-schema)         | The Jobs that apply the schema         |
| [dashboard-kaptain-api](https://github.com/kube-kaptain/dashboard-kaptain-api)                     | The api                                |
| [dashboard-kaptain-ui-standalone](https://github.com/kube-kaptain/dashboard-kaptain-ui-standalone) | The site                               |

And two HTTPRoutes of its own, on one hostname:

| Route                         | Paths             | To                    | Who comes this way |
|-------------------------------|-------------------|-----------------------|--------------------|
| `${ProductShortName}`         | `/api`, then `/`  | The api, then the site | Browsers           |
| `${ProductShortName}-ingest`  | `/api/v1/ingest`  | The api               | Agents             |

Agents have a route of their own so that whatever is asked of browsers on
the main one, such as a sign-in, is not asked of them. An agent proves which
environment it is with its token. The longer path wins wherever both match.

The agent is not in this product. It goes in each environment that is to be
shown: see
[dashboard-kaptain-agent](https://github.com/kube-kaptain/dashboard-kaptain-agent).

Sign-in is not in it either. For Envoy Gateway and OpenID Connect, deploy
[dashboard-kaptain-envoy-gateway-oidc](https://github.com/kube-kaptain/dashboard-kaptain-envoy-gateway-oidc)
beside it.


## What an Environment Must Give It

| Token                                      | What it is                                                              |
|--------------------------------------------|-------------------------------------------------------------------------|
| `DashboardKaptainProduct/Hostname`         | The dashboard's hostname                                                |
| `DashboardKaptainProduct/GatewayNamespace` | The namespace of the Gateway the routes attach to                       |
| `DashboardKaptainApi/Config`               | The api's config, as JSON on one line                                   |
| `DashboardKaptainApi/AgentTokenDigests`    | One JSON object: each environment's name to the SHA-256 of its token    |
| `DashboardKaptainDb/SchemaUser`            | The name of the database user that makes schema changes                 |
| `DashboardKaptainDb/SchemaPassword`        | Its password                                                            |
| `DashboardKaptainDb/ApiUser`               | The name of the database user the api reads and writes rows as          |
| `DashboardKaptainDb/ApiPassword`           | Its password                                                            |

The last five are secrets.

`DashboardKaptainProduct/GatewayName` defaults to
`vendor-envoy-gateway-proxy`. The contents' own defaults are in their repos.
