# General Usage

Check if a file exists

```javascript
yield storage.exists('path/to/file.txt')
```

Read Files

```javascript
yield storage.get('path/to/file.txt')
```

Write Files

```javascript
yield storage.put('path/to/file.txt', 'content')
```

Append Files

```javascript
yield storage.append('path/to/file.txt', 'content')
```

Prepend Files

```javascript
yield storage.prepend('path/to/file.txt', 'content')
```

Delete Files

```javascript
yield storage.delete('path/to/file.txt')
```

Move Files

```javascript
yield storage.move('path/to/file.txt', 'path/to/newfile.txt')
```

Copy Files
```javascript
yield storage.copy('path/to/file.txt', 'path/to/copy.txt')
```