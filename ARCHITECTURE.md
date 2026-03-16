# Architecture

This page describes the high-level architecture of the DataFlow application.

The application originally started as a monolithic Python script of approximately **8500 lines** and was later refactored into a modular architecture.

The refactoring aimed to improve:

- maintainability
- readability
- extensibility
- developer onboarding

---

# High-level structure

The project is organized into multiple functional layers.

```
Application bootstrap
Core modules
Utilities
Services
Database helpers
User interface
Resources
```

---

# Application entry point

Main file:

```
DataFlow 2.0.0.py
```

This file acts as the **application bootstrap**.

Responsibilities:

- application startup
- logging configuration
- configuration loading
- initialization of internationalization
- loading application services
- launching the main user interface

---

# Application startup flow

The logical startup sequence follows this order.

```
initialize application
↓
load configuration
↓
initialize i18n
↓
initialize services
↓
launch MainWindow
```

The entry point should remain as lightweight as possible and should primarily orchestrate the application initialization.

Application logic should be implemented in separate modules.