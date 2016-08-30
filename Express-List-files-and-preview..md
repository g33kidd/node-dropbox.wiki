```javascript
var dropbox = require('node-dropbox');
```
<br>Below code will list files of specific folder.
```javascript
app.get("/api/dropbox/files/:path", function(req, res) {
	var api = dropbox.api(req.user.dropbox.access_token);
	api.getMetadata('/'+req.params.path, function(err, res, body) {
		res.json(body.contents);
	});
});
```
<br>Below code will preview an image from dropbox.
```javascript
app.get('/api/dropbox/image/:path', function(req, res){
	var api = dropbox.api(req.user.dropbox.access_token);
	api.getFilePipe('/'+req.params.path).pipe(res);
});
```