# Development Notes

This page collects technical notes and lessons learned during development.

---

# Tkinter and Flatpak

During packaging experiments, Flatpak distribution was evaluated.

Problem encountered:

Tkinter graphical rendering inside Flatpak environment produced unacceptable visual results.

Conclusion:

Flatpak packaging was abandoned for this project.

---

# Packaging complexity

Python desktop applications require careful packaging to ensure:

• correct resource paths  
• bundled Python runtime  
• reliable execution environment  

Different strategies were evaluated before reaching the current distribution formats.

---

# Resource path resolution

One common issue in packaged applications is locating resources correctly.

The resource_utils module was introduced to handle this problem.

It ensures that resources are found correctly in:

development environment  
installed package  
portable AppImage  

---

# Long term goals

Possible future improvements:

• dedicated APT repository  
• improved automatic updates for Linux  
• additional language support  

---

# Lessons learned

Important development lessons:

• keep architecture simple  
• avoid unnecessary dependencies  
• document packaging decisions  
• maintain reproducible build procedures  

These notes help future maintenance and development.
