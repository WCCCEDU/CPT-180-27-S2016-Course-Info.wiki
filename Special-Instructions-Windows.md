###MinGW

#### Download MinGW

Prepared for Lab Computers: https://app.box.com/s/s9bfonguea3abz3o6onzevogbh2h081p Extract this somewhere in your home directory and then point Clion to it under Preferences|Settings -> Toolchains

For your own computer install: http://sourceforge.net/projects/mingw/files/Installer/mingw-get-setup.exe/download Install the items in this picture:
![Mingw install settings](https://raw.githubusercontent.com/wiki/WCCCEDU/CPT-180-27-S2016-Course-Info/images/MinGW/mingw_options.png)

You do this by clicking on the checkboxes next to the installable items then go to __Installation__ and processing things marked for installation.

#### Setup ToolChain in Clion
1. Open __Settings__ menu from the __File__ menu and find the __Build, Execution, Deployment__ section
    ![Clion Settings for Build / Toolchains](https://raw.githubusercontent.com/wiki/WCCCEDU/CPT-180-27-S2016-Course-Info/images/MinGW/settings.png)
2. Click the __...__ to define the path for __Use MinGW Home__ and point it to your local MinGW so the directory structure looks like this:
    ![Clion setup mingw toolchain](https://raw.githubusercontent.com/wiki/WCCCEDU/CPT-180-27-S2016-Course-Info/images/MinGW/mingw_dir_struct.png)