Generates SQL command for [SELECT] with [tsquery].

```javascript
sql.selectTsquery(table, query, [tsvector], [options]);
// table: table name
// query: plain query words
// tsvector: tsvector ("tsvector")
// options:  options {columns, order, limit, normalization}
// .columns: select columns (*)
// .order:   order rows? (false)
// .limit:   limit rows (0 => no)
// .normalization: rank normalization (0 => ignores the document length)
```

```javascript
const sql = require('extra-sql');

sql.selectTsquery('columns', 'total fat');
// SELECT * FROM "columns" WHERE "tsvector" @@ plainto_tsquery('total fat');
 
sql.selectTsquery('columns', 'total fat', '"tsvector"', {columns: '"code"'});
// SELECT "code" FROM "columns" WHERE "tsvector" @@ plainto_tsquery('total fat');
 
sql.selectTsquery('columns', 'total fat', '"tsvector"', {order: true, limit: 1, normalization: 2});
// SELECT * FROM "columns" WHERE "tsvector" @@ plainto_tsquery('total fat') ORDER BY ts_rank("tsvector", plainto_tsquery('total fat'), 2) DESC LIMIT 1;
```

[SELECT]: https://www.w3schools.com/sql/sql_select.asp
[tsquery]: https://www.postgresql.org/docs/10/static/datatype-textsearch.html#DATATYPE-TSQUERY
