## 📁 routes/index.js
```javascript
const express = require('express');
const router = express.Router();

const documents = require('./documents');
const versions = require('./versions');
const comments = require('./comments');
const categories = require('./categories');
const tags = require('./tags');
const attachments = require('./attachments');
const access = require('./accessControl');
const favorites = require('./favorites');
const users = require('./users');

router.use('/documents', documents);
router.use('/versions', versions);
router.use('/comments', comments);
router.use('/categories', categories);
router.use('/tags', tags);
router.use('/attachments', attachments);
router.use('/access', access);
router.use('/favorites', favorites);
router.use('/users', users);

module.exports = router;
```

## 📁 routes/documents.js
```javascript
const express = require('express');
const router = express.Router();
const documentController = require('../controllers/documentController');

router.post('/', documentController.createDocument);
router.get('/', documentController.listDocuments);
router.get('/:id', documentController.getDocument);
router.put('/:id', documentController.updateDocument);
router.delete('/:id', documentController.deleteDocument);

module.exports = router;
```