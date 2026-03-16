# Distribution

This page documents the packaging and distribution formats used for DataFlow.

The project supports both Windows and Linux environments.

---

# Windows distribution

The Windows version of DataFlow is distributed through:

Microsoft Store

Advantages:

• simplified installation
• automatic updates
• standard Windows deployment model

The Windows package bundles the Python runtime and all required resources.

---

# Linux distribution

Two formats are currently supported.

Debian package (.deb)

Example file:

dataflow_2.0.0_amd64.deb

Installation:

sudo dpkg -i dataflow_2.0.0_amd64.deb

Installed file structure:

/usr/bin/dataflow  
/usr/share/dataflow/  

Launcher

/usr/bin/dataflow

This script launches the application using the bundled environment.

Application resources are stored under:

/usr/share/dataflow/

---

# AppImage distribution

AppImage provides a portable Linux distribution format.

Characteristics:

• single executable file  
• no installation required  
• portable across distributions  

Example:

DataFlow-x86_64.AppImage

Execution:

chmod +x DataFlow-x86_64.AppImage  
./DataFlow-x86_64.AppImage  

The AppImage bundles:

• Python runtime  
• application code  
• resources  
• dependencies  

---

# Packaging goals

The distribution system aims to:

• minimize installation complexity  
• ensure portability  
• avoid dependency issues  
• allow users to run the application easily  
