## 📁 routes/index.js
```javascript
import express from 'express';

import documents from './documents.js';
import versions from './versions.js';
import comments from './comments.js';
import categories from './categories.js';
import tags from './tags.js';
import attachments from './attachments.js';
import access from './accessControl.js';
import favorites from './favorites.js';
import users from './users.js';

const router = express.Router();

router.use('/documents', documents);
router.use('/versions', versions);
router.use('/comments', comments);
router.use('/categories', categories);
router.use('/tags', tags);
router.use('/attachments', attachments);
router.use('/access', access);
router.use('/favorites', favorites);
router.use('/users', users);

export default router;
```

## 📁 routes/documents.js
```javascript
import express from 'express';
import * as documentController from '../controllers/documentController.js';

const router = express.Router();

router.post('/', documentController.createDocument);
router.get('/', documentController.listDocuments);
router.get('/:id', documentController.getDocument);
router.put('/:id', documentController.updateDocument);
router.delete('/:id', documentController.deleteDocument);

export default router;
```