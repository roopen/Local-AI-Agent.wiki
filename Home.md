# News Aggregation

## Overview
All News Clients must implement the BaseNewsClientSettings class and the class name must end in NewsSettings. This is verified with a test. This is because all news clients are automatically added to Service Collection via reflection.

## Workflow diagram

```plaintext
+---------------------------+
|   NewsClientSettings      |
|   (e.g. JapanTimes)       |
+---------------------------+
          |
          v
+---------------------------+
|   AddHttpClient           |
|   (Configure HttpClient)  |
+---------------------------+
          |
          v
+---------------------------+
|   NewsService             |
|   - LoadAllNews()         |
|   - GetNews()             |
+---------------------------+
          |
          v
+---------------------------+
|   Fetch RSS/Atom Feed     |
|   via HTTP                |
+---------------------------+
          |
          v
+---------------------------+
|   SyndicationFeed         |
|   (Parse XML Feed)        |
+---------------------------+
          |
          v
+---------------------------+
|   Filter news by keyword  |
|   (User prompt is read    |
|   during startup by AI    |
|   and turned into a       |
|   keyword list)           |
+---------------------------+
          |
          v
+---------------------------+
|   Filter news by vectors  |
+---------------------------+
          |
          v
+---------------------------+
|   Save to Vector Database |
+---------------------------+
          |
          v
+---------------------------+
|   AI Chat Service         |
|   (Loads NewsItems        |
|   from Vector DB)         |
+---------------------------+

