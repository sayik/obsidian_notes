- DB rollbacks are rare and to avoid it I follow these steps
1. Don't add new required fields with default values. Add new columns as nullable, then do a data migration to fill in data, then another migration to make it not nullable and set the default.
2. Don't change types of existing fields
