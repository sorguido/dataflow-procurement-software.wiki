# Architecture

This page describes the internal structure of the DataFlow application.

The application follows a **simple modular architecture** centered around a main execution script and several supporting modules.

---

# Main entry point

Main executable script:

DataFlow.py

Responsibilities:

• application startup  
• initialization of GUI  
• loading resources  
• coordinating modules  
• handling application lifecycle  

The script launches the Tkinter interface and manages the overall flow of the application.

---

# Core modules

database_manager.py

Responsibilities:

• create database connection  
• initialize SQLite schema  
• execute queries  
• manage data persistence  

The database manager isolates database logic from the GUI layer.

---

resource_utils.py

Utility module responsible for locating application resources.

Problem solved:

When the application is packaged (deb, AppImage, etc.), the filesystem layout changes compared to development environment.

This module resolves paths for:

• resources  
• documentation  
• locale files  
• database files  

Typical tasks:

* detect runtime path  
* detect packaged environment  
* return correct absolute resource paths  

---

# Resources

The application uses multiple resource folders.

locale/

Contains translation files used by gettext.

docs/

Documentation and reference material bundled with the application.

add_data/

Additional data resources used by the application.

These resources must be correctly located both in development mode and installed mode.

---

# Graphical Interface

GUI framework:

Tkinter

Reasons for choosing Tkinter:

• built-in Python library  
• no external GUI dependencies  
• high portability  
• stable across platforms  

The GUI layer communicates with the database manager to display and modify data.

---

# Database

Database system:

SQLite

Reasons:

• embedded database  
• no server required  
• extremely portable  
• reliable for local applications  

Database file is stored locally and accessed directly by the application.

---

# Design philosophy

The architecture prioritizes:

• clarity over complexity  
• minimal dependencies  
• easy debugging  
• straightforward packaging  

The goal is to keep the application understandable even after long development pauses.
