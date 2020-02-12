Generates SQL command for [table exists check].

```javascript
sql.tableExists(name);
// name: table name
```

```javascript
const sql = require('extra-sql');

sql.tableExists('food');
// SELECT EXISTS (SELECT 1 FROM information_schema.tables WHERE table_name='food');
```

[table exists check]: https://stackoverflow.com/questions/20582500/how-to-check-if-a-table-exists-in-a-given-schema
