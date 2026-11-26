---
title: "docs/developers/agent-api-openapi.yaml at main"
source: "https://github.com/warpdotdev/docs/blob/main/developers/agent-api-openapi.yaml"
author:
published:
created: 2026-11-25
description:
tags:
  - "clippings"
---
1
/networking/policies:

get:

summary: List built-in network policies

description: |

Return Warp-managed network policies grouped by name, with every published

version and its included allowed hosts. Use a name and version in networkPolicy.extends.

Policies do not include the platform's system-required egress rules.

operationId: listNetworkPolicies

tags:

\- networking

security:

\- bearerAuth: \[\]

responses:

'200':

description: 'Built-in policies sorted by name, with versions sorted lexicographically'

content:

application/json:

schema:

$ref: '#/components/schemas/ListNetworkPoliciesResponse'

'401':

description: Authentication required

content:

application/problem+json:

schema:

$ref: '#/components/schemas/Error'

/networking/egress-ranges:

get:

summary: List Warp-hosted agent egress ranges

description: |

Return the canonical IP network ranges used by outbound requests from

Warp-hosted agents.

operationId: getEgressRanges

tags:

\- networking

security:

\- bearerAuth: \[\]

parameters:

\- $ref: '#/components/parameters/TeamUidHeaderParam'

responses:

'200':

description: Current Warp-hosted agent egress ranges

content:

application/json:

schema:

$ref: '#/components/schemas/EgressRangesResponse'

'401':

description: Authentication required

content:

application/problem+json:

schema:

$ref: '#/components/schemas/Error'

'500':

description: Internal server error

content:

application/problem+json:

schema:

$ref: '#/components/schemas/Error'

/factory:

get:

summary: List factories

description: |

List factories accessible to the authenticated principal, restricted

to the request's active team when one is set. An optional team\_uid

query parameter overrides the active team and restricts results to a

single team, and an optional search query parameter filters by a

case-insensitive substring match on the factory name or alias.

operationId: listFactories

tags:

\- factory

security:

\- bearerAuth: \[\]

parameters:

\- $ref: '#/components/parameters/TeamUidHeaderParam'

\- name: team\_uid

in: query

description: |

Optional team UID to filter factories by ownership. Takes

required: false

schema:

type: string

\- name: search

in: query

description: |

Case-insensitive substring search over the factory name and

alias.

required: false

schema:

type: string

\- name: sort\_by

in: query

description: Field used to sort factories. Title comparisons are case-insensitive.

required: false

schema:

type: string

enum:

\- updated\_at

\- created\_at

\- title

default: updated\_at

\- name: sort\_order

in: query

description: Direction used to sort factories.

required: false

schema:

type: string

enum:

\- asc

\- desc

default: desc

\- name: limit

in: query

description: 'Maximum number of factories to return (default 50, max 100).'

required: false

schema:

type: integer

minimum: 1

maximum: 100

\- name: cursor

in: query

description: |

To get the next page, pass \`page\_info.next\_cursor\` from the previous

response and keep the same sorting. Omitted \`sort\_by\` and \`sort\_order\`

use their defaults (\`updated\_at\` and \`desc\`), even when a cursor is

provided. If the resolved sorting differs from the cursor, the

request returns HTTP 400. For example, after requesting

\`sort\_by=title&sort\_order=asc\`, repeat both parameters with

\`cursor=<next\_cursor>\` to continue in ascending title order.

required: false

schema:

type: string

responses:

'200':

description: List of factories

content:

application/json:

schema:

$ref: '#/components/schemas/ListFactoriesResponse'

'400':

$ref: '#/components/schemas/Error'

FactoryAccessDenied:

description: Factory access is not enabled for the authenticated principal

content:

application/problem+json:

schema:

$ref: '#/components/schemas/Error'

FactoryMetricsRateLimited:

description: |

The caller has used up the request budget shared by the factory

metrics endpoints. Wait the number of seconds in Retry-After, then

retry.

headers:

Retry-After:

description: Seconds to wait before retrying.

schema:

type: integer

content:

application/problem+json:

schema:

$ref: '#/components/schemas/Error'

openapi: 3.2.0

info:

title: Warp Platform API

version: 1.0.0

description: |

API for creating, managing, and querying factory and cloud agent runs.

Send work to factories, start standalone agents, list runs, and retrieve

detailed run information.

contact:

name: Warp Support

url: 'https://docs.warp.dev'

email: support@warp.dev

license:

name: Proprietary

servers:

\- url: 'https://app.warp.dev/api/v1'

description: Warp Server

tags:

\- name: agent

summary: Agents

description: Operations for running and managing cloud agents

\- name: schedules

summary: Scheduled Agents

parent: agent

description: Operations for creating and managing scheduled agents

\- name: factory

summary: Factories

description: Operations for creating and managing factories

\- name: factory-notifications

summary: Inbox Notifications

parent: factory

description: Operations for viewing and managing factory inbox notifications

\- name: factory-metrics

summary: Metrics

parent: factory

description: Operations for querying factory cost and productivity metrics

\- name: factory-scorers

summary: Scorers

parent: factory

description: Operations for creating and managing scorers

\- name: factory-benchmarks

summary: Benchmarks

parent: factory

description: 'Operations for managing benchmark suites, tasks, runs, trials, and results'

\- name: factory-permissions

summary: Permissions

parent: factory

description: Operations for viewing and managing Factory permission roles

\- name: networking

summary: Networking

parent: agent

description: Networking information for Warp-hosted agents