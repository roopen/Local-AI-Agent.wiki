# News Aggregation and AI Chat System

## Overview
This system fetches news from RSS/Atom feeds, filters the content, stores relevant news vectors in a database, and provides AI-driven chat services.

## Architecture Diagram

```plaintext
+-------------------+
| NewsClientSettings|
| (e.g. JapanTimes) |
+-------------------+
          |
          v
+-------------------+
|  AddHttpClient    |
|  (Configure       |
|   HttpClient)     |
+-------------------+
          |
          v
+-------------------+
|  NewsService      |
|  - LoadAllNews()  |
|  - GetNews()      |
+-------------------+
          |
          v
+-------------------+
|  Fetch RSS/Atom   |
|  Feed via HTTP    |
+-------------------+
          |
          v
+-------------------+
|  SyndicationFeed  |
|  (Parse XML Feed) |
+-------------------+
          |
          v
+-------------------+
|  Filter news by   |
|  keyword          |
+-------------------+
          |
          v
+-------------------+
|  Filter news by   |
|  vectors          |
+-------------------+
          |
          v
+-------------------+
|  Save to Vector   |
|  Database         |
+-------------------+
          |
          v
+-------------------+
|  AI Chat Service  |
|  (Loads NewsItems |
|   from Vector DB) |
+-------------------+
