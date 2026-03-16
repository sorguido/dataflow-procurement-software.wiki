DataFlow supports document attachments associated with RFQs.

Attachments are used to store supporting documentation related to procurement requests and supplier quotations.

---

# Supported attachment types

Attachments may include:

- internal documents
- supplier quotations
- reference files
- procurement documentation

The system is designed to support generic file types.

---

# Attachment operations

The application supports several attachment operations.

Upload  
Attach files to an RFQ.

Download  
Retrieve previously attached files.

Export  
Export RFQ data and related documents.

File sanitization  
Ensure filenames are valid and safe for storage.

---

# File handling

Attachment handling includes several safety mechanisms:

- filename sanitization
- controlled file paths
- validation before saving

These mechanisms prevent invalid or unsafe file operations.

---

# Integration with RFQ workflow

Attachments are associated with RFQ records in the database.

Typical workflow:

```
Create RFQ
Attach documents
Store attachment metadata
Retrieve documents when viewing RFQ
```

Attachment metadata is stored in the SQLite database while the actual files are stored in the filesystem.

---

# Design goals

The attachment system aims to provide:

- reliable document storage
- safe file handling
- easy integration with RFQ workflows