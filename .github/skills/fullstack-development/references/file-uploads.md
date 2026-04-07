# File Upload Patterns

## Basic File Upload (Express + Multer)

### Server-Side Setup

```javascript
// middleware/fileUpload.js
const multer = require("multer");
const path = require("path");
const fs = require("fs");

// Create upload directory if it doesn't exist
const uploadDir = path.join(__dirname, "../uploads");
if (!fs.existsSync(uploadDir)) {
  fs.mkdirSync(uploadDir, { recursive: true });
}

// Storage configuration
const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    cb(null, uploadDir);
  },
  filename: (req, file, cb) => {
    // Generate unique filename
    const uniqueSuffix = Date.now() + "-" + Math.round(Math.random() * 1e9);
    cb(null, uniqueSuffix + path.extname(file.originalname));
  },
});

// File filter (validate type and size)
const fileFilter = (req, file, cb) => {
  // Allowed MIME types
  const allowedMimes = ["image/jpeg", "image/png", "application/pdf"];

  if (allowedMimes.includes(file.mimetype)) {
    cb(null, true);
  } else {
    cb(new Error(`File type ${file.mimetype} not allowed`));
  }
};

// Create multer instance
const upload = multer({
  storage,
  fileFilter,
  limits: {
    fileSize: 10 * 1024 * 1024, // 10MB limit
  },
});

module.exports = upload;
```

### Upload Endpoint

```javascript
// routes/uploads.js
const express = require("express");
const upload = require("../middleware/fileUpload");
const { authMiddleware } = require("../middleware/auth");
const path = require("path");
const fs = require("fs");

const router = express.Router();

router.post(
  "/upload",
  authMiddleware,
  upload.single("file"),
  async (req, res, next) => {
    try {
      if (!req.file) {
        return res.status(400).json({ error: "No file uploaded" });
      }

      // Save file reference to database
      const fileRecord = await fileService.saveFileRecord({
        userId: req.user.id,
        originalName: req.file.originalname,
        storedName: req.file.filename,
        mimeType: req.file.mimetype,
        size: req.file.size,
      });

      res.status(201).json({
        id: fileRecord.id,
        name: fileRecord.originalName,
        url: `/api/files/download/${fileRecord.id}`,
        size: fileRecord.size,
      });
    } catch (error) {
      next(error);
    }
  },
);

// Download file
router.get("/download/:id", authMiddleware, async (req, res, next) => {
  try {
    const fileRecord = await fileService.getFile(req.params.id);

    if (!fileRecord) {
      return res.status(404).json({ error: "File not found" });
    }

    // Verify ownership
    if (fileRecord.userId !== req.user.id) {
      return res.status(403).json({ error: "Not authorized" });
    }

    const filePath = path.join(__dirname, "../uploads", fileRecord.storedName);

    res.download(filePath, fileRecord.originalName);
  } catch (error) {
    next(error);
  }
});

module.exports = router;
```

## Cloud Storage (AWS S3 / Azure Blob)

### AWS S3 Upload

```javascript
// services/s3Service.js
const AWS = require("aws-sdk");
const multer = require("multer");
const multerS3 = require("multer-s3");
const path = require("path");

const s3 = new AWS.S3({
  accessKeyId: process.env.AWS_ACCESS_KEY_ID,
  secretAccessKey: process.env.AWS_SECRET_ACCESS_KEY,
});

// S3-specific multer configuration
const uploadS3 = multer({
  storage: multerS3({
    s3: s3,
    bucket: process.env.AWS_BUCKET_NAME,
    acl: "private",
    metadata: (req, file, cb) => {
      cb(null, { fieldName: file.fieldname });
    },
    key: (req, file, cb) => {
      const key = `${req.user.id}/${Date.now()}${path.extname(file.originalname)}`;
      cb(null, key);
    },
  }),
  fileFilter: (req, file, cb) => {
    const allowedMimes = ["image/jpeg", "image/png", "application/pdf"];
    if (allowedMimes.includes(file.mimetype)) {
      cb(null, true);
    } else {
      cb(new Error("File type not allowed"));
    }
  },
  limits: { fileSize: 50 * 1024 * 1024 }, // 50MB
});

// Get signed download URL
async function getDownloadUrl(s3Key) {
  return new Promise((resolve, reject) => {
    s3.getSignedUrl(
      "getObject",
      {
        Bucket: process.env.AWS_BUCKET_NAME,
        Key: s3Key,
        Expires: 3600, // 1 hour
      },
      (err, url) => {
        if (err) reject(err);
        resolve(url);
      },
    );
  });
}

module.exports = { uploadS3, getDownloadUrl };
```

### Azure Blob Storage Upload

```javascript
// services/azureBlobService.js
const { BlobServiceClient } = require("@azure/storage-blob");
const multer = require("multer");
const path = require("path");

const blobServiceClient = BlobServiceClient.fromConnectionString(
  process.env.AZURE_STORAGE_CONNECTION_STRING,
);

const containerClient = blobServiceClient.getContainerClient("uploads");

// Upload to blob
async function uploadToBlob(file, userId) {
  const blobName = `${userId}/${Date.now()}${path.extname(file.originalname)}`;
  const blockBlobClient = containerClient.getBlockBlobClient(blobName);

  await blockBlobClient.upload(file.buffer, file.size);

  return {
    blobName,
    url: blockBlobClient.url,
    size: file.size,
  };
}

// Get shared access signature (signed URL)
async function getDownloadUrl(blobName) {
  const blockBlobClient = containerClient.getBlockBlobClient(blobName);

  // Generate SAS URL
  const sasUrl = generateBlobSASUrl(
    process.env.AZURE_STORAGE_ACCOUNT_NAME,
    "uploads",
    blobName,
    process.env.AZURE_STORAGE_ACCOUNT_KEY,
  );

  return sasUrl;
}

module.exports = { uploadToBlob, getDownloadUrl };
```

## Frontend File Upload (React)

### Simple File Input Component

```javascript
// components/FileUpload.jsx
import { useRef, useState } from "react";
import apiClient from "../services/apiClient";

function FileUpload() {
  const fileInputRef = useRef(null);
  const [uploading, setUploading] = useState(false);
  const [error, setError] = useState(null);
  const [uploadedFile, setUploadedFile] = useState(null);

  const handleFileSelect = async (e) => {
    const file = e.target.files?.[0];
    if (!file) return;

    await uploadFile(file);
  };

  const uploadFile = async (file) => {
    setUploading(true);
    setError(null);

    try {
      const formData = new FormData();
      formData.append("file", file);

      const { data } = await apiClient.post("/api/uploads", formData, {
        headers: {
          "Content-Type": "multipart/form-data",
        },
      });

      setUploadedFile(data);
    } catch (err) {
      setError(err.response?.data?.error || "Upload failed");
    } finally {
      setUploading(false);
    }
  };

  return (
    <div className="file-upload">
      <input
        ref={fileInputRef}
        type="file"
        onChange={handleFileSelect}
        disabled={uploading}
        style={{ display: "none" }}
      />

      <button
        onClick={() => fileInputRef.current?.click()}
        disabled={uploading}
      >
        {uploading ? "Uploading..." : "Choose File"}
      </button>

      {error && <p style={{ color: "red" }}>{error}</p>}

      {uploadedFile && (
        <div>
          <p>Uploaded: {uploadedFile.name}</p>
          <a href={uploadedFile.url} download>
            Download
          </a>
        </div>
      )}
    </div>
  );
}

export default FileUpload;
```

### Drag-and-Drop Upload

```javascript
// components/DragDropUpload.jsx
import { useState } from "react";
import apiClient from "../services/apiClient";

function DragDropUpload() {
  const [isDragging, setIsDragging] = useState(false);
  const [files, setFiles] = useState([]);
  const [uploading, setUploading] = useState(false);

  const handleDragOver = (e) => {
    e.preventDefault();
    setIsDragging(true);
  };

  const handleDragLeave = (e) => {
    e.preventDefault();
    setIsDragging(false);
  };

  const handleDrop = async (e) => {
    e.preventDefault();
    setIsDragging(false);

    const droppedFiles = Array.from(e.dataTransfer.files);
    await uploadFiles(droppedFiles);
  };

  const uploadFiles = async (fileList) => {
    setUploading(true);

    for (const file of fileList) {
      const formData = new FormData();
      formData.append("file", file);

      try {
        const { data } = await apiClient.post("/api/uploads", formData);
        setFiles((prev) => [...prev, data]);
      } catch (error) {
        console.error(`Failed to upload ${file.name}:`, error);
      }
    }

    setUploading(false);
  };

  return (
    <div
      onDragOver={handleDragOver}
      onDragLeave={handleDragLeave}
      onDrop={handleDrop}
      style={{
        border: isDragging ? "2px solid blue" : "2px dashed gray",
        padding: "20px",
        textAlign: "center",
        cursor: "pointer",
      }}
    >
      {uploading ? (
        <p>Uploading...</p>
      ) : (
        <p>Drag and drop files here or click to choose</p>
      )}

      <ul>
        {files.map((file) => (
          <li key={file.id}>
            {file.name} - <a href={file.url}>Download</a>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default DragDropUpload;
```

### Upload Progress

```javascript
// components/FileUploadWithProgress.jsx
import { useState } from "react";
import apiClient from "../services/apiClient";

function FileUploadWithProgress() {
  const [progress, setProgress] = useState(0);
  const [uploading, setUploading] = useState(false);

  const handleUpload = async (file) => {
    const formData = new FormData();
    formData.append("file", file);

    setUploading(true);
    setProgress(0);

    try {
      await apiClient.post("/api/uploads", formData, {
        headers: { "Content-Type": "multipart/form-data" },
        onUploadProgress: (progressEvent) => {
          const percentCompleted = Math.round(
            (progressEvent.loaded * 100) / progressEvent.total,
          );
          setProgress(percentCompleted);
        },
      });
    } catch (error) {
      console.error("Upload failed:", error);
    } finally {
      setUploading(false);
    }
  };

  return (
    <div>
      <input
        type="file"
        onChange={(e) => e.target.files?.[0] && handleUpload(e.target.files[0])}
      />
      {uploading && (
        <div>
          <p>Uploading: {progress}%</p>
          <progress value={progress} max="100" />
        </div>
      )}
    </div>
  );
}

export default FileUploadWithProgress;
```

## Security Best Practices

✅ **DO**

- Validate file type on backend (don't trust client extension)
- Limit file size (enforce limits in middleware)
- Scan uploaded files for malware
- Store files outside web root (not served directly)
- Rename files to prevent path traversal attacks
- Use cloud storage (S3, Azure) for scalability
- Implement access control (verify ownership before download)
- Store file metadata (original name, size, upload time, user)

❌ **DON'T**

- Trust file extensions
- Allow executable files to be uploaded
- Store files in version control
- Serve files with incorrect MIME types
- Allow unlimited file sizes
- Expose database IDs in download URLs
- Upload to web root without sanitization

---

Return to [Fullstack Development Skill](../SKILL.md)
