This page defines the recommended practices for contributing to the DataFlow codebase.

---

# General principles

When developing new features or modifying existing code, prefer:

- small focused modules
- reusable utilities
- minimal code duplication
- clear separation between UI and logic

---

# Code organization

Application logic should be organized according to the existing project structure:

```
core modules
utilities
services
database helpers
UI modules
```

Avoid introducing large blocks of logic in the application entry point.

---

# UI separation

User interface code should remain separated from business logic.

UI modules should focus only on:

- displaying data
- collecting user input
- delegating operations to services or database layers

---

# Utility modules

Utility modules should:

- remain stateless
- contain reusable helper functions
- avoid dependencies on application logic

---

# Maintainability

Developers should aim to keep the codebase:

- readable
- modular
- well documented

Large monolithic modules should be avoided whenever possible.

---

# Documentation

When introducing new modules or major features:

- update the Wiki documentation
- document the purpose of the module
- describe the intended usage

Good documentation improves long-term maintainability of the project.