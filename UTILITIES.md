The `utils` package contains reusable helper functions independent from the business logic of the application.

These modules are designed to be **stateless and reusable**.

---

# string_utils.py

Handles string manipulation utilities.

Examples:

- username generation
- accent stripping
- string normalization

Purpose:

Provide consistent string handling across the application.

---

# format_utils.py

Handles formatting of numeric values.

Examples:

- quantity formatting
- parsing numbers using comma decimal separators

Purpose:

Ensure consistent formatting between the UI and the database layer.

---

# validation_utils.py

Handles input validation and formatting.

Examples:

- filename sanitization
- date conversion for database storage
- price formatting

Purpose:

Centralize validation logic and prevent duplicated validation code.

---

# window_utils.py

Contains helper functions for Tkinter window management.

Examples:

- centering windows
- calculating optimal window size
- setting window icons

Purpose:

Ensure consistent window behaviour across the application.

---

# resource_utils.py

Handles file path resolution.

This module ensures that resources can be loaded correctly in both:

- development environment
- packaged environments (PyInstaller, Linux packages)

Typical usage:

```
resource_path("docs/manual.pdf")
```

---

# user_utils.py

Handles user configuration and identity.

Examples:

- locating configuration files
- loading user identity
- saving user preferences

---

# i18n_utils.py

Handles internationalization through the gettext library.

Responsibilities include:

- initializing the language system
- loading translation files
- providing localized UI helpers

Supported languages currently include:

- Italian
- English