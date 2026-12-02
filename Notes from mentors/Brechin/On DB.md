- DB rollbacks are rare and to avoid it I follow these steps
1. Don't add new required fields with default values. Add new columns as nullable, then do a data migration to fill in data, then another migration to make it not nullable and set the default.
2. Don't change types of existing fields
3. Add indexes where it helps your most common queries. If you need to index larger tables and you're using Postgres, add them "concurrently".
4. Don't drop columns that are in use. Remove code references first and _then_ remove it.

The key words to search for here are "zero downtime migrations"