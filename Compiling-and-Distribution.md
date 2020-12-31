To build the Server Forge app into an exe file, you need pyinstaller. To install pyinstaller, run the following command in a terminal.

```bat
pip install pyinstaller
```

Once pyinstaller is installed, you can use the premade scripts in [sf.bat](https://github.com/BLM16/Server-Forge/blob/master/sf.bat).

To build the app in development/debug mode which provides more specific error messages and debug info, run the following command in a terminal from the root of this project, or by specifying the path to the batch file:

```bat
sf devbuild
```

To build the app for distribution without debug info, use this command:

```bat
sf build
```

For more information on the premade scripts and usage of [sf.bat](https://github.com/BLM16/Server-Forge/blob/master/sf.bat), look at [this page](https://github.com/BLM16/Server-Forge/wiki/Using-sf.bat).