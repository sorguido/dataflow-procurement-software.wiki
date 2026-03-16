# DataFlow Wiki

Technical documentation for the **DataFlow – Procurement Software** project.

DataFlow is a desktop application developed in **Python using Tkinter**, designed to support procurement and purchasing workflows.
The application is distributed for **Windows and Linux** and uses **SQLite** as embedded database.

This Wiki documents the internal architecture, packaging system, internationalization, and technical decisions made during development.

---

# Project overview

Main characteristics:

• Desktop application  
• Python language  
• Tkinter graphical interface  
• SQLite database  
• No external dependencies required at runtime  
• Portable architecture  

DataFlow is designed to work in corporate environments where installation of complex software stacks is often restricted.

---

# Supported platforms

Current supported distributions:

Windows

* Microsoft Store package

Linux

* Debian package (.deb)  
* Portable AppImage  

Future possibilities:

* APT repository distribution  
* additional Linux packaging formats  

---

# Repository structure (high level)

The repository contains:

Application source code  
Database management modules  
Resource folders  
Localization files  
Packaging scripts  

---

# Wiki sections

Architecture  
Detailed explanation of the application internal structure.  

Distribution  
Description of packaging and installation systems.  

Translations  
Explanation of the gettext internationalization system.  

Development Notes  
Technical lessons learned during development and packaging.  

---

# Philosophy of the project

DataFlow follows a few core principles:

• simplicity of deployment  
• minimal external dependencies  
• portability across operating systems  
• maintainability of Python codebase  

The goal is to keep the application easy to install and maintain even in restricted IT environments.
