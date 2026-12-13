<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/kalzit-mark-dark.svg">
    <img src="images/kalzit-mark-light.svg" alt="Kalzit mark" width="80" height="80">
  </picture>
</p>

<h1 align="center">Kalzit</h1>

<p align="center"><strong>Your data, in the shape it already has.</strong></p>

<p align="center">
  <a href="https://kalzit.dev/"><img src="https://img.shields.io/badge/website-kalzit.dev-2a2520" alt="Website: kalzit.dev"></a>
  <a href="https://github.com/Kalzit-dev/Kalzit/releases/latest"><img src="https://img.shields.io/github/v/release/Kalzit-dev/Kalzit?label=release&color=2a2520" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/license-AGPL--3.0-2a2520" alt="License: AGPL-3.0">
  <img src="https://img.shields.io/badge/platforms-Windows%20%7C%20Linux-2a2520" alt="Platforms: Windows and Linux">
</p>

<p align="center">
  <a href="https://kalzit.dev/">Website</a> ·
  <a href="https://github.com/Kalzit-dev/Kalzit/releases/latest">Download</a> ·
  <a href="https://github.com/Kalzit-dev/Kalzit/blob/main/docs/guide/README.md">User guide</a> ·
  <a href="https://github.com/Kalzit-dev/Kalzit">Source code</a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/dashboard-overview-dark.webp">
    <img src="images/dashboard-overview-light.webp" alt="A Kalzit dashboard with key figures, line charts, bars and a table" width="860">
  </picture>
</p>

Kalzit is a self-hosted platform for visualizing and analyzing data: dashboards, Explore,
analysis steps, alerting, reports, data sources, organizations, teams and roles. Document
databases and graph databases are native data shapes next to SQL, metrics and traces: a MongoDB
result stays a set of documents, a Cypher result stays a graph, a trace stays a tree of spans.
Nothing is turned into a table unless you add that step yourself.

The server is one binary with the web interface built in. It runs on Windows and Linux, also
without internet access. Kalzit is free software under the AGPL-3.0 and self-hosted only; there
is no cloud offering.

## What it does

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/graph-network-dark.webp">
        <img src="images/graph-network-light.webp" alt="A graph of nodes and edges on the Kalzit canvas">
      </picture>
      <p><strong>Graphs as graphs.</strong> Neo4j, Memgraph and TigerGraph results on a canvas,
      with graph algorithms and pattern search.</p>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/documents-pipeline-dark.webp">
        <img src="images/documents-pipeline-light.webp" alt="A MongoDB pipeline with its documents in Kalzit">
      </picture>
      <p><strong>Documents as documents.</strong> MongoDB results keep their nested shape, with
      visible projection steps when you want a table.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/explore-steps-dark.webp">
        <img src="images/explore-steps-light.webp" alt="Explore with analysis steps in Kalzit">
      </picture>
      <p><strong>Explore and analysis steps.</strong> Query any source, then filter, join, reduce
      and reshape in steps you can see and change.</p>
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="images/graph-explorer-dark.webp">
        <img src="images/graph-explorer-light.webp" alt="The graph explorer in Kalzit">
      </picture>
      <p><strong>For the whole team.</strong> Organizations, teams and roles, alerting, reports by
      mail, share links and snapshots, provisioning from Git.</p>
    </td>
  </tr>
</table>

**Sources:** PostgreSQL, MySQL and MariaDB, SQL Server, SQLite, ClickHouse, MongoDB, Neo4j,
Memgraph, TigerGraph, Prometheus, InfluxDB, Elasticsearch and OpenSearch, Tempo and Jaeger, and
more; the [user guide](https://github.com/Kalzit-dev/Kalzit/blob/main/docs/guide/README.md) lists
them all.

## Repositories

| Repository | What it holds |
| --- | --- |
| [Kalzit](https://github.com/Kalzit-dev/Kalzit) | Server (Rust) and web interface (React), releases, user guide |
| [kalzit-plugins](https://github.com/Kalzit-dev/kalzit-plugins) | Registry of community plugins and the signed plugin catalog |
| [kalzit-visual](https://github.com/Kalzit-dev/kalzit-visual) | Reference screenshots for Kalzit's visual comparison |

## Get involved

- Questions, bugs and ideas: open an issue in the repository it concerns.
- Contributions: read [CONTRIBUTING](https://github.com/Kalzit-dev/Kalzit/blob/main/CONTRIBUTING.md) first.
- Security problems: report them privately as described in the
  [security policy](https://github.com/Kalzit-dev/Kalzit/security/policy), never in a public issue.
