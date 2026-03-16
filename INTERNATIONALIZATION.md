DataFlow supports multiple languages using the **GNU gettext** internationalization system.

The goal is to keep the user interface fully translatable without modifying application logic.

---

# Translation system

The application uses the Python implementation of gettext.

Translations are separated from the source code using standard gettext message catalogs.

Benefits of this approach:

- industry-standard localization system
- easy addition of new languages
- separation between code and translated strings
- maintainable translation workflow

---

# Directory structure

Translation files are stored in the `locale` directory.

```
locale/
│
├─ it/
│   └─ LC_MESSAGES/
│       └─ dataflow.mo
│
├─ en/
│   └─ LC_MESSAGES/
│       └─ dataflow.mo
```

Each language contains compiled gettext files.

---

# Initialization

Translations are initialized during application startup.

Initialization flow:

```
initialize application
load configuration
initialize i18n
launch UI
```

The initialization installs the translation function globally.

---

# Translation function

The `_()` function is used throughout the codebase to translate UI strings.

Example:

```
_("Save")
```

At runtime this function resolves the appropriate translation based on the selected language.

---

# Supported languages

Currently supported languages:

Italian  
English

Additional languages can be added by creating new directories in the `locale` folder and compiling the translation files.

---

# Design considerations

The translation system was implemented to ensure:

- easy extension to new languages
- minimal impact on application code
- consistent UI localization