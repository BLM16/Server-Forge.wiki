Server Forge uses the following folder structure:

| Folder / File                                                                       |  Overview                                                         |
| --------------------------------------------------------------------------------    | ----------------------------------------------------------------- |
| [public](https://github.com/BLM16/Server-Forge/tree/master/public)                  | Assets used outside of the project go here such as the banner and icon used in this readme. |
| [Server Forge](https://github.com/BLM16/Server-Forge/tree/master/Server%20Forge)    | All code and related assets go here such as the [UI](https://github.com/BLM16/Server-Forge/tree/master/Server%20Forge/UI) scripts and the [favicon](https://github.com/BLM16/Server-Forge/blob/master/Server%20Forge/assets/Favicon.ico) used in those windows. The server file [templates](https://github.com/BLM16/Server-Forge/tree/master/Server%20Forge/templates) also reside here. |
| [Main.py](https://github.com/BLM16/Server-Forge/blob/master/Server%20Forge/Main.py) | This is the main file for the project. It handles rendering the GUIs in order, storing server information, and creating server files. |
| [sf.bat](https://github.com/BLM16/Server-Forge/blob/master/sf.bat)                  | This batch file has premade scripts to help with compiling the project. This is the equivalent to a makefile. |

Server Forge uses Tkinter for the GUI. Tkinter comes preinstalled with python and it allows you to create simple GUIs, which we use in this project to have a visual way for users to provide server information. For more information on tkinter, look at [python's docs](https://docs.python.org/3/library/tkinter.html).