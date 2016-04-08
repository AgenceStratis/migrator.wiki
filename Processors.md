`processors` are integrated functions that can change values of your data

##### Set
Set the value of this column to a new one
```yaml
- set: Hello
```

##### Copy
Copy a column value
```yaml
- copy: text
```

##### Upper, Lower and Camel Case
Change content case
```yaml
- upper_case
- lower_case
- camel_case
```

##### Replace
Replace a string by another
```yaml
- replace: ['é', 'e']
```

##### Replace
Replace a string by another
```yaml
- replace: ['é', 'e']
```

##### HTML Entities
Decode HTML entities like `&nbsp;`
```yaml
- html_entity_decode
```

##### Strip Tags
Remove HTML tags like `<br>`
```yaml
- strip_tags
```

##### Split and Join
Split a string into an array or join an array to a string<br>
Be careful, if your data contains arrays when passed to the Writer, it may cause problems!
```yaml
- split: '-'
- join: '/'
```

##### Math
A set of math functions
```yaml
- add: 10
- sub: 5.2
- mult: 0.2
- div: 20
- mod: 50
```

##### Array Elements
Get array element
```yaml
- first
- last
```