# Core Modules

This page describes the primary modules responsible for the core functionality of the application.

---

# constants.py

Purpose:

Centralized configuration values used across the application.

Typical contents include:

- window dimensions
- layout constants
- UI spacing
- default configuration values

Benefits:

- avoids hardcoding values across multiple modules
- ensures consistent UI behavior
- simplifies maintenance

---

# database_manager.py

This module represents the **main interface to the SQLite database**.

Responsibilities include:

- opening database connections
- executing SQL queries
- reading RFQ data
- writing RFQ data
- managing attachments metadata
- handling database transactions

The module acts as the primary **data access layer** of the application.