![CommandLine](https://raw.githubusercontent.com/SAP/macOS-icon-generator/main/readme_images/Banner_creation_via_command_line.gif)

Icons supports command line use. To use the `icons_cli` command line tool, run

```
/Applications/Icons.app/Contents/Resources/icons_cli
```

followed by the option you want to use.


The `icons_cli` command line tool requires the following options to work:

```
/Applications/Icons.app/Contents/Resources/icons_cli -i <PathToApp> -o <PathToOutput>
```

Creates the same three default output files as the Finder extension. For example.

![CommandLine](https://raw.githubusercontent.com/SAP/macOS-icon-generator/main/readme_images/command_line.png)

This creates an `install.png` and `uninstall.png` and an animated png `uninstall_animated.png` of Privileges.app’s icon on the currently login user’s Desktop.

For assistance, please run the following command to display all available options:

```
/Applications/Icons.app/Contents/Resources/icons_cli
```

![CommandLine](https://raw.githubusercontent.com/SAP/macOS-icon-generator/main/readme_images/command_line_options.png) 