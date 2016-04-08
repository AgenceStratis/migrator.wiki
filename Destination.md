`dest` defines process output, it can be a db or a file

### CLI

###### Example
```yaml
dest:
    type: cli
```

### JSON

###### Options
<table>
<tr><td>string</td><td>filename</td><td>Path to json file</td></tr>
<tr><td>boolean</td><td>pretty</td><td>Readable output</td></tr>
<tr><td>boolean</td><td>unicode</td><td>Convert unicode characters</td></tr>
</table>

###### Example
```yaml
dest:
    type: json
    filename: file.json
    pretty: true
```


### CSV

###### Options
<table>
<tr><td>string</td><td>filename</td><td>Path to csv file</td></tr>
<tr><td>string</td><td>delimiter</td><td>Value separator</td></tr>
<tr><td>string</td><td>enclosure</td><td>Strings enclosure</td></tr>
<tr><td>boolean</td><td>header</td><td>Insert header in the first line</td></tr>
</table>

###### Example
```yaml
dest:
    type: csv
    filename: file.csv
    header: true
```


### DB

###### Options
<table>
<tr><td>string</td><td>dbtype</td><td>Database type: mysql, oracle, postgresql, etc...</td></tr>
<tr><td>string</td><td>dbname</td><td>Database name</td></tr>
<tr><td>string</td><td>host</td><td>Host server IP or DNS</td></tr>
<tr><td>string</td><td>table</td><td>Table name</td></tr>
<tr><td>string</td><td>username</td><td></td></tr>
<tr><td>string</td><td>password</td><td></td></tr>
<tr><td>string</td><td>unique</td><td>Use update if these item fields match another item(s)</td></tr>
</table>

###### Example
```yaml
dest:
    type: db
    dbname: io
    host: 8.8.8.8
    table: test
    unique: [ uid ]
```
