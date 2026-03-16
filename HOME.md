# DataFlow – Developer Wiki

Technical documentation for the **DataFlow – Procurement Software** project.

This Wiki documents the internal architecture of the DataFlow codebase and provides guidance for developers who want to understand, maintain, or contribute to the project.

The content is derived from the original Developer Guide and reorganized into a structured Wiki.

---

# Project overview

DataFlow is a desktop application written in **Python** using **Tkinter** for the graphical interface and **SQLite** as the database backend.

The software is designed to support procurement workflows and RFQ (Request for Quotation) processes.

Main functional areas include:

- RFQ creation and management
- supplier quotations
- document attachments
- Excel import/export
- SQDC analysis
- multilingual interface

---

# Technology stack

Language  
Python

GUI  
Tkinter

Database  
SQLite

Internationalization  
gettext

---

# Distribution

The application is distributed on multiple platforms.

Windows  
Microsoft Store package.

Linux  
Debian package (.deb)  
AppImage portable executable.

---

# Repository structure

```
dataflow/
│
├─ DataFlow 2.0.0.py
├─ constants.py
├─ database_manager.py
│
├─ utils/
├─ services/
├─ database/
├─ ui/
│   ├─ dialogs/
│   └─ windows/
│
├─ locale/
├─ docs/
└─ add_data/
```

---

# Wiki contents

Architecture  
Application structure and startup flow.

Core Modules  
Main modules responsible for application logic.

Utilities  
Reusable helper modules.

Services and Database  
Operational services and database helpers.

User Interface  
Structure of UI windows and dialogs.

Internationalization  
Language and translation system.

Attachments and File Management  
Handling of RFQ attachments and documents.

Refactoring History  
History of architectural changes.

Development Guidelines  
Coding guidelines for contributors.

Testing Strategy  
Manual testing checklist.

Versioning  
Project versioning model.

Contributing  
How to contribute to the project.