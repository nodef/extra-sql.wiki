Generates SQL command for [CREATE VIEW].

```javascript
sql.createView(name, query, [options]);
// name:  view name
// query: view query
// options: options
```

```javascript
const sql = require('extra-sql');

sql.createView('food_code', 'SELECT "code" FROM "food"');
// CREATE OR REPLACE VIEW "food_code" AS SELECT "code" FROM "food";
```

[CREATE VIEW]: https://www.w3schools.com/sql/sql_view.asp
