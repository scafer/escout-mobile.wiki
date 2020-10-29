# Architecture - High Level Design

**By:** Sandro Ferreira - July. 2, 2020

## 1. Navigation Pages

<p align="center">
  <img src="resources/images/page_navigation_diagram_en.svg" title="" width="75%" height="75%"/>
</p>

## 2. Navigation Actions

<p align="center">
  <img src="resources/images/page_goals_nav_flow_diagram_en.svg" title="" width="75%" height="75%"/>
</p>

## 3. Relational Model

<p align="center">
  <img src="resources/images/escout_client_database_schema.png" title="Database schema" width="75%" height="75%"/>
</p>

### 3.1. Considerations

* This database saves the game data on the device for offline use.
* There isn't foreign keys to simplify database CRUD operations.
