The graphical interface of DataFlow is built using **Tkinter**.

The UI layer is separated into two main components:

```
ui/
├─ dialogs/
└─ windows/
```

This separation improves modularity and readability of the UI code.

---

# Windows

Directory:

```
ui/windows/
```

Contains large application windows.

Example:

```
view_request_window.py
```

Responsibilities of this window include:

- viewing RFQ details
- editing RFQ data
- managing suppliers
- managing attachments
- exporting RFQ data
- grid-based editing of RFQ items

This window represents one of the core workflows of the application.

---

# Dialogs

Directory:

```
ui/dialogs/
```

Contains smaller modal windows and dialogs.

Examples include:

- language selection dialogs
- progress dialogs
- reference editing dialogs
- user identity dialogs

Dialogs are designed to be self-contained components responsible for specific UI tasks.