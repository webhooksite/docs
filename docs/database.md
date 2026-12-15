---
title: Databases
nav_order: 390
---

# Webhook.site Databases

Store and process data in the Webhook.site Cloud using Databases. Built right in to Webhook.site, Databases provide a fully-featured PostgreSQL-compatible database. You can create and remove tables, create columns and run queries in the Console. 

<div class="center">
<a href="https://webhook.site/control-panel/databases" class="md-button md-button--default no-underline">Create Database</a>
</div>

With Webhook.site Custom Actions, you can interact with your Database to store, update, retrieve and remove data by SQL Query whenever a Webhook.site URL or E-mail Address receives a hit.

Additionally, with Webhook.site's simple API, you can manage your Database, including running SQL queries.

## Video Demos

<center><iframe width="100%" height="315" src="https://www.youtube.com/embed/kC60gBbsrlE" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></center>

<center><iframe width="100%" height="315" src="https://www.youtube.com/embed/76dRU4zH5Kg" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe></center>

## Screenshots

<figure markdown="span">
  ![Webhook.site Database Console](/images/database_console.png){ width="500" }
  <figcaption>Webhook.site Database Console</figcaption>
</figure>

<figure markdown="span">
  ![Webhook.site Database in Custom Action editor](/images/database_action_editor.png){ width="500" }
  <figcaption>Webhook.site Database in Custom Action editor</figcaption>
</figure>

## Under the hood

Webhook.site Databases are powered by CockroachDB, providing a fault-tolerant, secure and highly available PostgreSQL-compatible environment for your data. With Webhook.site Databases, you don't have to worry about maintenance, uptime, backups as Webhook.site Cloud continually manages and scales the database clusters upon demand to ensure performance.

## Pricing and availability

!!! news
    As an introductory offer, all Webhook.site subscriptions include 1 free `DB-S` Webhook.site Database instance.

### Pricing Table

|         | `DB-S` Small | `DB-M` Medium      | `DB-L` Large       | `DB-X` Custom   |
|---------|--------------|--------------------|--------------------|-----------------|
| Storage | 100 mb       | 1 gb               | 5 gb               | Custom          |
| Tables  | 1            | 3                  | 10                 | Custom          |
| Pricing | $0/mo        | $10/mo ($100/year) | $25/mo ($250/year) | Contact [Support](https://webhook.baseticket.help) |

To purchase or provision a Database, go to [Databases](https://webhook.site/control-panel/databases) in Control Panel.

To upgrade a database instance, Contact [Support](https://webhook.baseticket.help).