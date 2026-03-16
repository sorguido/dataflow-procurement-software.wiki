# Translations

DataFlow supports multiple languages through the GNU gettext internationalization system.

---

# Translation system

The project uses:

gettext

This system separates source code from translated strings.

Advantages:

• standard internationalization system  
• easy addition of new languages  
• maintainable translation files  

---

# Translation files

Two main file types are used.

.po files

Portable Object files.

Contain human readable translations.

Example:

msgid "Open file"  
msgstr "Apri file"  

---

.mo files

Machine Object files.

Compiled binary versions of .po files used by the application at runtime.

---

# Directory structure

locale/

Inside this directory translations are organized by language.

Example structure:

locale/  
it/  
LC_MESSAGES/  
dataflow.po  
dataflow.mo  

Additional languages can be added by creating new folders.

---

# Adding a new language

Typical workflow:

1 translate existing .po file  
2 create new language directory  
3 place .po file inside locale structure  
4 compile .po into .mo file  
5 restart application  

Example new language:

German

locale/de/LC_MESSAGES/dataflow.po

---

# Runtime language selection

The application loads translations dynamically depending on user language settings.

The gettext library resolves translated strings automatically during execution.
