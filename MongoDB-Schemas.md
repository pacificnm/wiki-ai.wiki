# 📦 MongoDB Schemas (camelCase)

This page defines the MongoDB document structures for each core collection in the AI Wiki Markup App. All field names follow camelCase convention.

---

## 📄 Document Collection

### Fields

| Field Name        | Description                              | Type             |
|-------------------|------------------------------------------|------------------|
| _id               | Unique document ID (MongoDB ObjectId)    | ObjectId         |
| userId            | Reference to the user who owns the doc   | ObjectId         |
| title             | Document title                           | String           |
| description       | Optional description or subtitle         | String           |
| tags              | User-defined tags                        | [String]         |
| autoTags          | AI-generated tags                        | [String]         |
| summary           | AI-generated summary                     | String           |
| currentVersionId  | ID of the current version                | ObjectId         |
| versionHistory    | List of version IDs                      | [ObjectId]       |
| categoryIds       | Linked categories                        | [ObjectId]       |
| commentIds        | Linked comments                          | [ObjectId]       |
| attachmentPaths   | File paths or URLs                       | [String]         |
| createdAt         | Creation date                            | Date             |
| updatedAt         | Last update date                         | Date             |

### Mongoose Schema

```js
import mongoose from 'mongoose';

const documentSchema = new mongoose.Schema({
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  title: { type: String, required: true },
  description: { type: String },
  tags: [String],
  autoTags: [String],
  summary: { type: String },
  currentVersionId: { type: mongoose.Schema.Types.ObjectId, ref: 'Version' },
  versionHistory: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Version' }],
  categoryIds: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Category' }],
  commentIds: [{ type: mongoose.Schema.Types.ObjectId, ref: 'Comment' }],
  attachmentPaths: [String],
  createdAt: { type: Date, default: Date.now },
  updatedAt: { type: Date, default: Date.now }
});

export default mongoose.model('Document', documentSchema);
```

## 🧾 Version Collection

### Fields

| Field Name   | Description                       | Type       |
|--------------|-----------------------------------|------------|
| _id          | Unique version ID                 | ObjectId   |
| documentId   | Linked document ID                | ObjectId   |
| markdown     | GitHub-flavored markdown content  | String     |
| createdBy    | User who created the version      | ObjectId   |
| reason       | Optional reason for this version  | String     |
| createdAt    | Timestamp for version creation    | Date       |

### Mongoose Schema

```js
import mongoose from 'mongoose';

const versionSchema = new mongoose.Schema({
  documentId: { type: mongoose.Schema.Types.ObjectId, ref: 'Document', required: true },
  markdown: { type: String, required: true },
  createdBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  reason: { type: String },
  createdAt: { type: Date, default: Date.now }
});

export default mongoose.model('Version', versionSchema);
```
## 🗂 Category Collection

### Fields

| Field Name   | Description                                | Type       |
|--------------|--------------------------------------------|------------|
| _id          | Unique category ID                         | ObjectId   |
| name         | Display name of the category               | String     |
| slug         | URL-safe identifier (e.g., "ai-tools")     | String     |
| description  | Optional description of the category       | String     |
| parentId     | Reference to parent category (if nested)   | ObjectId   |
| path         | Full slug path for nesting (e.g., ["ai","chatgpt"]) | [String] |
| depth        | Level in the hierarchy (0 = root)          | Number     |

### Mongoose Schema

```js
import mongoose from 'mongoose';

const categorySchema = new mongoose.Schema({
  name: { type: String, required: true },
  slug: { type: String, required: true, unique: true },
  description: { type: String },
  parentId: { type: mongoose.Schema.Types.ObjectId, ref: 'Category' },
  path: [{ type: String }],
  depth: { type: Number, default: 0 }
});
```
## 💬 Comment Collection

### Fields

| Field Name   | Description                                      | Type       |
|--------------|--------------------------------------------------|------------|
| _id          | Unique comment ID                                | ObjectId   |
| documentId   | Reference to the associated document             | ObjectId   |
| versionId    | (Optional) Linked version if comment is version-specific | ObjectId |
| userId       | Reference to the user who created the comment    | ObjectId   |
| text         | Comment content                                  | String     |
| location     | (Optional) Reference marker in markdown (e.g., line or section) | String     |
| createdAt    | Timestamp for when the comment was created       | Date       |

### Mongoose Schema

```js
const mongoose = require('mongoose');

const commentSchema = new mongoose.Schema({
  documentId: { type: mongoose.Schema.Types.ObjectId, ref: 'Document', required: true },
  versionId: { type: mongoose.Schema.Types.ObjectId, ref: 'Version' },
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  text: { type: String, required: true },
  location: { type: String },
  createdAt: { type: Date, default: Date.now }
});
```
## 📎 Attachment Collection

### Fields

| Field Name     | Description                                           | Type       |
|----------------|-------------------------------------------------------|------------|
| _id            | Unique attachment ID                                  | ObjectId   |
| documentId     | Reference to the document this attachment belongs to  | ObjectId   |
| versionId      | (Optional) Reference to a specific version            | ObjectId   |
| uploadedBy     | User who uploaded the file                            | ObjectId   |
| fileName       | Original file name                                    | String     |
| filePath       | File system path or URL to the stored file            | String     |
| fileType       | MIME type (e.g., "application/pdf")                   | String     |
| size           | File size in bytes                                    | Number     |
| createdAt      | Upload timestamp                                      | Date       |

### Mongoose Schema

```js
const mongoose = require('mongoose');

const attachmentSchema = new mongoose.Schema({
  documentId: { type: mongoose.Schema.Types.ObjectId, ref: 'Document', required: true },
  versionId: { type: mongoose.Schema.Types.ObjectId, ref: 'Version' },
  uploadedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  fileName: { type: String, required: true },
  filePath: { type: String, required: true },
  fileType: { type: String },
  size: { type: Number },
  createdAt: { type: Date, default: Date.now }
});
```
## 👤 User Collection

### Fields

| Field Name     | Description                                      | Type       |
|----------------|--------------------------------------------------|------------|
| _id            | Unique user ID (MongoDB ObjectId)               | ObjectId   |
| firebaseUid    | Firebase Authentication UID                      | String     |
| displayName    | Full name or display name                        | String     |
| email          | User's email address                             | String     |
| role           | User role (`"user"` or `"admin"`)                | String     |
| profileImage   | Optional URL or path to profile image            | String     |
| createdAt      | Timestamp for when the user account was created | Date       |
| lastLogin      | Timestamp of most recent login                   | Date       |

### Mongoose Schema

```js
const mongoose = require('mongoose');

const userSchema = new mongoose.Schema({
  firebaseUid: { type: String, required: true, unique: true },
  displayName: { type: String },
  email: { type: String, required: true, unique: true },
  role: { type: String, enum: ['user', 'admin'], default: 'user' },
  profileImage: { type: String },
  createdAt: { type: Date, default: Date.now },
  lastLogin: { type: Date }
});
```
## 📋 Log Collection

### Fields

| Field Name     | Description                                           | Type       |
|----------------|-------------------------------------------------------|------------|
| _id            | Unique log entry ID                                   | ObjectId   |
| level          | Log level (`"info"`, `"warn"`, `"error"`, `"debug"`)  | String     |
| message        | Summary message or label for the log                  | String     |
| context        | Additional context (e.g., "Auth", "OpenAI", "Upload") | String     |
| userId         | (Optional) Reference to the user involved             | ObjectId   |
| meta           | Additional metadata (stack trace, payloads, etc.)     | Mixed (Object) |
| timestamp      | When the log was created                              | Date       |

### Mongoose Schema

```js
const mongoose = require('mongoose');

const logSchema = new mongoose.Schema({
  level: { type: String, enum: ['info', 'warn', 'error', 'debug'], required: true },
  message: { type: String, required: true },
  context: { type: String },
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User' },
  meta: { type: mongoose.Schema.Types.Mixed },
  timestamp: { type: Date, default: Date.now }
});
```

## 🧠 AI Suggestion Collection

### Fields

| Field Name     | Description                                                   | Type       |
|----------------|---------------------------------------------------------------|------------|
| _id            | Unique suggestion ID                                          | ObjectId   |
| documentId     | Reference to the document the suggestion was generated for    | ObjectId   |
| versionId      | (Optional) Reference to the version the suggestion applies to | ObjectId   |
| type           | Type of suggestion (`"tag"`, `"summary"`, `"title"`, etc.)    | String     |
| suggestion     | Suggested value or output (e.g., array of tags, summary text) | Mixed      |
| modelUsed      | AI model used (e.g., `"gpt-4"`)                               | String     |
| promptUsed     | Prompt sent to the AI for this suggestion                     | String     |
| createdBy      | Source: `"system"` (automatic) or `"user"` (manual rerun)     | String     |
| createdAt      | Timestamp when suggestion was created                         | Date       |

### Mongoose Schema

```js
const mongoose = require('mongoose');

const aiSuggestionSchema = new mongoose.Schema({
  documentId: { type: mongoose.Schema.Types.ObjectId, ref: 'Document', required: true },
  versionId: { type: mongoose.Schema.Types.ObjectId, ref: 'Version' },
  type: { type: String, enum: ['tag', 'summary', 'title'], required: true },
  suggestion: { type: mongoose.Schema.Types.Mixed, required: true },
  modelUsed: { type: String },
  promptUsed: { type: String },
  createdBy: { type: String, enum: ['system', 'user'], default: 'system' },
  createdAt: { type: Date, default: Date.now }
});
```
## 🧑‍🤝‍🧑 Access Control Collection

Used to manage shared document access between users. Each entry defines the level of permission a specific user has on a specific document.

### Fields

| Field Name   | Description                                 | Type       |
|--------------|---------------------------------------------|------------|
| _id          | Unique access control entry ID              | ObjectId   |
| documentId   | ID of the shared document                   | ObjectId   |
| userId       | ID of the user being granted access         | ObjectId   |
| permission   | Access level (`"viewer"` or `"editor"`)     | String     |
| grantedBy    | ID of the user (typically owner or admin) who granted access | ObjectId   |
| createdAt    | Timestamp when access was granted           | Date       |

### Mongoose Schema

```js
const mongoose = require('mongoose');

const accessControlSchema = new mongoose.Schema({
  documentId: { type: mongoose.Schema.Types.ObjectId, ref: 'Document', required: true },
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  permission: { type: String, enum: ['viewer', 'editor'], required: true },
  grantedBy: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  createdAt: { type: Date, default: Date.now }
});
```
## ⭐ Favorite Collection

Tracks documents that users have marked as favorites for quick access or bookmarking.

### Fields

| Field Name   | Description                          | Type       |
|--------------|--------------------------------------|------------|
| _id          | Unique favorite entry ID             | ObjectId   |
| userId       | ID of the user who favorited         | ObjectId   |
| documentId   | ID of the favorited document         | ObjectId   |
| createdAt    | Timestamp when favorite was created  | Date       |

### Mongoose Schema

```js
const mongoose = require('mongoose');

const favoriteSchema = new mongoose.Schema({
  userId: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  documentId: { type: mongoose.Schema.Types.ObjectId, ref: 'Document', required: true },
  createdAt: { type: Date, default: Date.now }
});
```