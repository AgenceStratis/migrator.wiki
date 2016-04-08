`source` or `sources` define input files and data to read

### JSON

###### Options
<table>
<tr><td>string</td><td>filename</td><td>Path to json file</td></tr>
</table>

###### Example
```yaml
source:
    type: json
    filename: file.json
```


### CSV

###### Options
<table>
<tr><td>string</td><td>filename</td><td>Path to csv file</td></tr>
<tr><td>string</td><td>delimiter</td><td>Value separator</td></tr>
<tr><td>boolean</td><td>header</td><td>Use first line as header</td></tr>
</table>

###### Example
```yaml
source:
    type: csv
    filename: file.csv
```


### Excel

###### Options
<table>
<tr><td>string</td><td>filename</td><td>Path to json file</td></tr>
<tr><td>boolean</td><td>header</td><td>Use first line as header</td></tr>
<tr><td>integer</td><td>sheet</td><td>Page index to use</td></tr>
</table>

###### Example
```yaml
source:
    type: excel
    filename: file.xlsx
    sheet: 3
```


### DB

###### Options
<table>
<tr><td>string</td><td>dbtype</td><td>Database type: mysql, oracle, postgre, etc...</td></tr>
<tr><td>string</td><td>dbname</td><td>Database name</td></tr>
<tr><td>string</td><td>host</td><td>Host server IP or DNS</td></tr>
<tr><td>string</td><td>table</td><td>Table name</td></tr>
<tr><td>string</td><td>query</td><td>SQL query used to fetch data from db</td></tr>
<tr><td>string</td><td>username</td><td></td></tr>
<tr><td>string</td><td>password</td><td></td></tr>
</table>

###### Example
```yaml
source:
    type: db
    dbname: io
    host: 8.8.8.8
    table: test
```