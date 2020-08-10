## Models

Currently all coin models, category, type and coin, are only used as shells for each table.

- Currently, Repositories are where the stored procedures are called, helpers and traits help filter/merge data
- Models will be used for making complex queries from stored MySQL views and return arrays from stored procedures/functions.

## Views

Currently use bootstrap 4 templates

## Controllers

Controllers use the Repository Pattern.

- Centralization of the data access logic makes code easier to maintain
- All controllers are just variable and traffic managers to load views, no queries are called in any controllers.
- All Repository classes implement a main Interface