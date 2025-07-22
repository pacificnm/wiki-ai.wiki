# 🖥️ Client Code Integration

This section shows how to interact with the backend using clean React client-side code and services.

---

## 📁 Suggested Folder Structure

```
client/
├── components/
│   └── DocumentForm.js
├── pages/
│   └── documents/
│       ├── [id].js        # Document details page
│       └── create.js      # Document creation form
├── services/
│   └── api.js             # Reusable API helper
└── utils/
    └── constants.js
```

---

## ⚙️ API Service Helper

```js
// services/api.js
const API_BASE = 'http://localhost:3000/api';

export async function fetchJSON(endpoint, options = {}) {
  const res = await fetch(`${API_BASE}${endpoint}`, {
    headers: { 'Content-Type': 'application/json' },
    ...options,
  });
  if (!res.ok) throw new Error(`HTTP error ${res.status}`);
  return res.json();
}
```

---

## 📝 Create Document Form

```jsx
// components/DocumentForm.js
import React, { useState } from 'react';
import { fetchJSON } from '../services/api';

export default function DocumentForm() {
  const [formData, setFormData] = useState({
    title: '',
    body: '',
  });

  const handleChange = (e) => {
    setFormData(prev => ({ ...prev, [e.target.name]: e.target.value }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      const newDoc = await fetchJSON('/documents', {
        method: 'POST',
        body: JSON.stringify(formData),
      });
      alert('Created: ' + newDoc.title);
    } catch (err) {
      alert('Error: ' + err.message);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <label>Title:
        <input type="text" name="title" value={formData.title} onChange={handleChange} />
      </label><br />
      <label>Body:
        <textarea name="body" value={formData.body} onChange={handleChange}></textarea>
      </label><br />
      <button type="submit">Create Document</button>
    </form>
  );
}
```

---

## 📄 Fetch and Display Document

```jsx
// pages/documents/[id].js
import { useEffect, useState } from 'react';
import { useRouter } from 'next/router';
import { fetchJSON } from '../../services/api';

export default function DocumentDetail() {
  const [document, setDocument] = useState(null);
  const { query } = useRouter();

  useEffect(() => {
    if (query.id) {
      fetchJSON(`/documents/${query.id}`)
        .then(setDocument)
        .catch(console.error);
    }
  }, [query.id]);

  if (!document) return <p>Loading...</p>;

  return (
    <div>
      <h1>{document.title}</h1>
      <p>{document.body}</p>
    </div>
  );
}
```

---

## ✅ Summary

- The `api.js` service abstracts HTTP logic.
- Components and pages stay clean and declarative.
- Forms post data directly to the backend.
- Pages can fetch data and render dynamically.

Let me know if you want the client to use Axios, TanStack Query, Redux, or a different frontend framework.
