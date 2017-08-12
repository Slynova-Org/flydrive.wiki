# General Usage

Check if a file exists

```javascript
await storage.exists('path/to/file.txt')
```

Read Files

```javascript
await storage.get('path/to/file.txt')
```

Write Files

```javascript
await storage.put('path/to/file.txt', 'content')
```

Append Files

```javascript
await storage.append('path/to/file.txt', 'content')
```

Prepend Files

```javascript
await storage.prepend('path/to/file.txt', 'content')
```

Delete Files

```javascript
await storage.delete('path/to/file.txt')
```

Move Files

```javascript
await storage.move('path/to/file.txt', 'path/to/newfile.txt')
```

Copy Files
```javascript
await storage.copy('path/to/file.txt', 'path/to/copy.txt')
```