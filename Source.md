### CSV

###### Options
`string` **file** :  Path to csv file<br>
`string` **delimiter** : Value separator<br>
`bool` **header** : Use first line as header

###### Example
```yaml
source:
    type: csv
    filename: file.csv
    delimiter: ","
    header: true
```


### JSON

###### Options
`string` **file** : Path to json file

###### Example
```yaml
source:
  type: json
  filename: file.json
```


### SQL

###### Options
`string` **dbtype** : mysql, sqlite...<br>
`string` **dbname**<br>
`string` **host**<br>
`string` **username**<br>
`string` **password**<br>
`string` **charset**<br>
`string` **table**<br>
`string` **query**

###### Example
```yaml
source:
  type: db
  dbtype: mysql
  dbname: io
  host: localhost
  username: root
  table: test
```