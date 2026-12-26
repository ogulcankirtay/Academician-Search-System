# Academician Search System

A small Express + Neo4j web app that stores academics, their publications and publication types as a graph, and lets users search it live from the browser.

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-4581C3?logo=neo4j&logoColor=white)
![EJS](https://img.shields.io/badge/EJS-templates-B4CA65)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## Overview

Academician Search System models an academic network in a Neo4j graph database. An **admin** panel is used to add academics (*Akademisyen*), publications (*Yayın*) and publication types (*Tur*), and to connect them: a publication to its authors, a type to a publication, and academics to their co-workers. A **user** page offers two search boxes that query the graph as you type and show:

- for a publication: its type, venue, year and authors
- for an academic: their publications with type and year, plus the people they have worked with

The interface text is in Turkish. The package name (`yazlab2-3`) suggests the app was built as a university software laboratory assignment.

## Features

- **Login page** that routes the admin account to the admin panel and any other non-empty login to the search page
- **Admin panel** (`/admin`) with forms to create nodes and relationships, plus lists of all academics, publications and types in the graph
- **Live search** (`/kullanici`) that sends a `fetch` POST on every keystroke and renders the results without a page reload
- **Co-worker network**: linking two academics creates the relationship in both directions, so each shows up in the other's "Çalıştığı Kişiler" (people they worked with) list
- Server-side rendering with EJS and static assets (CSS, fonts, background image) served from `web/`

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | Node.js |
| Web framework | Express, body-parser, morgan (request logging) |
| Database | Neo4j, accessed via the official `neo4j-driver` (Bolt, `neo4j://`) |
| Views | EJS templates, plain HTML/CSS, vanilla JavaScript `fetch` |
| Dev tooling | nodemon |

## Graph data model

| Node label | Properties | Meaning |
| --- | --- | --- |
| `Akademisyen` | `ad` (full name) | Academic |
| `Yayın` | `ad` (title), `yıl` (year, integer) | Publication |
| `Tur` | `ad` (type name), `yer` (venue) | Publication type / venue |

| Relationship | Pattern | Created by |
| --- | --- | --- |
| `Yayin_IN` | `(:Yayın)-[:Yayin_IN]->(:Akademisyen)` | `POST /yayintoakademisyen/add` |
| `Tur_IN` | `(:Tur)-[:Tur_IN]->(:Yayın)` | `POST /turtoyayin/add` |
| `Ak_IN` | `(:Akademisyen)-[:Ak_IN]->(:Akademisyen)`, both directions | `POST /atoa/add` |

```mermaid
graph LR
    T["Tur (ad, yer)"] -->|"Tur_IN"| Y["Yayın (ad, yıl)"]
    Y -->|"Yayin_IN"| A["Akademisyen (ad)"]
    A -->|"Ak_IN"| B["Akademisyen (co-worker)"]
    B -->|"Ak_IN"| A
```

Example of the publication search query:

```cypher
MATCH (a)-[TUR_IN]->(n:Yayın {ad: $title}), (n)-[Yayin_IN]->(b:Akademisyen)
RETURN a, b, n
```

## Architecture

```
Browser (EJS pages + fetch)  ──HTTP──>  Express (app.js)  ──Bolt──>  Neo4j (localhost:7687)
```

Everything lives in a single `app.js`: it configures Express, opens a Neo4j driver with a few long-lived sessions, defines the routes, runs Cypher with `session.run(...)`, and either renders an EJS view or returns JSON for the search endpoints. The app listens on port **3000**.

## Project structure

```
.
├── app.js              # Express server, Neo4j connection, all routes and Cypher queries
├── package.json
├── views/
│   ├── a.ejs           # Login page
│   ├── index.ejs       # Admin panel (create nodes/relationships, list graph contents)
│   └── kullanici.ejs   # User search page (live publication / academic search)
└── web/                # Static assets: css/, fonts/, images/
```

## Routes

| Method | Path | Description |
| --- | --- | --- |
| GET | `/` | Login page |
| POST | `/giris` | Handle login; redirect to `/admin` or `/kullanici` |
| GET | `/admin` | Admin panel listing all `Akademisyen`, `Yayın` and `Tur` nodes |
| GET | `/kullanici` | User search page |
| POST | `/arastirmaci/add` | Create an `Akademisyen` (form fields `ad`, `soyad`) |
| POST | `/yayin/add` | Create a `Yayın` (`ad`, `yıl`) |
| POST | `/tur/add` | Create a `Tur` (`ad`, `yer`) |
| POST | `/yayintoakademisyen/add` | Link a publication to an academic (`aadi`, `yadi`) |
| POST | `/turtoyayin/add` | Link a type to a publication (`tadi`, `yadi`) |
| POST | `/atoa/add` | Link two academics as co-workers (`a1adi`, `a2adi`) |
| POST | `/getData` | JSON search by publication title (body field `paylod`) |
| POST | `/getaData` | JSON search by academic name (body field `paylod`) |

## Getting started

### Prerequisites

- Node.js
- A running Neo4j instance (Neo4j Desktop, Docker or a local install) reachable over Bolt

### 1. Start Neo4j

For example with Docker:

```bash
docker run -d --name neo4j -p 7474:7474 -p 7687:7687 \
  -e NEO4J_AUTH=neo4j/<your-password> neo4j
```

### 2. Configure the connection

The connection is set directly in `app.js` on the `neo4j.driver(...)` call:

- **URI**: `neo4j://localhost:7687`
- **Username** and **password**: the two arguments to `neo4j.auth.basic(user, password)`

Change these to match your database. The admin login check is also hardcoded in the `/giris` route.

### 3. Install and run

```bash
git clone https://github.com/ogulcankirtay/Academician-Search-System.git
cd Academician-Search-System
npm install
node app.js        # or: npx nodemon app.js
```

Open <http://localhost:3000>, sign in, then use the admin panel to add data and the search page to explore it.

## Screenshots

<!-- Add screenshots of the login page, admin panel and search page here. -->

## Author

Developed by [Oğulcan Kırtay](https://github.com/ogulcankirtay)
