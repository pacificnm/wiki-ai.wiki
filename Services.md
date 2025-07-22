## 📁 Folder Structure for Services
```
services/
├── documentService.js
├── versionService.js
├── commentService.js
├── tagService.js
├── categoryService.js
├── fileService.js
├── accessControlService.js
├── favoriteService.js
```

### 📄 services/documentService.js
```javascript
const Document = require('../models/Document');

/**
 * Create a new document
 * @param {Object} data - Document data
 * @returns {Promise<Document>}
 */
async function createDocument(data) {
  return await Document.create(data);
}

/**
 * Get a document by ID
 * @param {string} id
 * @returns {Promise<Document|null>}
 */
async function getDocumentById(id) {
  return await Document.findById(id).populate('tags categories');
}

/**
 * Update a document by ID
 * @param {string} id
 * @param {Object} updates
 * @returns {Promise<Document|null>}
 */
async function updateDocument(id, updates) {
  return await Document.findByIdAndUpdate(id, updates, { new: true });
}

/**
 * Delete a document by ID
 * @param {string} id
 * @returns {Promise<void>}
 */
async function deleteDocument(id) {
  await Document.findByIdAndDelete(id);
}

module.exports = {
  createDocument,
  getDocumentById,
  updateDocument,
  deleteDocument,
};
```
### 📄 services/versionService.js
```javascript
const Version = require('../models/Version');

/**
 * Get all versions for a document
 * @param {string} documentId
 * @returns {Promise<Version[]>}
 */
async function getVersionsByDocument(documentId) {
  return await Version.find({ documentId }).sort({ createdAt: -1 });
}

/**
 * Get a single version by ID
 * @param {string} versionId
 * @returns {Promise<Version|null>}
 */
async function getVersionById(versionId) {
  return await Version.findById(versionId);
}

/**
 * Create a version snapshot for a document
 * @param {Object} data
 * @returns {Promise<Version>}
 */
async function createVersion(data) {
  return await Version.create(data);
}

module.exports = {
  getVersionsByDocument,
  getVersionById,
  createVersion,
};
```
### 📄 services/tagService.js
```javascript
const Tag = require('../models/Tag');

/**
 * Find or create tags
 * @param {string[]} tagNames
 * @returns {Promise<Tag[]>}
 */
async function findOrCreateTags(tagNames) {
  const tags = await Promise.all(tagNames.map(async (name) => {
    const existing = await Tag.findOne({ name });
    return existing || await Tag.create({ name });
  }));

  return tags;
}

module.exports = {
  findOrCreateTags,
};
```
