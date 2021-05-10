## Examples

### JavaScript

#### File upload with generated client

```javascript
this.client.postUploadProfile({
    prob: 0.9,
    profile: [new File(["contents1"], 'file1.txt'), new File(["contents2"], 'file2.txt')]
}, function (p) {});
```