# Resources

- [electron builder docs](https://www.electron.build/)
- [NSIS simple tutorials](https://nsis.sourceforge.io/Simple_tutorials)
- [NSIS All tutorials](https://nsis.sourceforge.io/Category:Tutorials)
- [NSIS User Manual](https://documentation.help/NSIS/Contents.html)

On structuraid-desktop we are using Electron, the project was set up using [ERB (Electron React Boilerplate)](https://github.com/electron-react-boilerplate/electron-react-boilerplate). ERB uses by default a package called [electron-builder](https://www.electron.build/) to pack the app and generate the installers for each OS.

Some misc findings:

- electron-builder will pack the file for the OS of the host where it’s running (e.g, if we are running the app in macOS, it will build the app for macOS). Therefore we will need a dev environment in a windows machine.
- For windows, electron-builder uses NSIS as the tool to generate the .exe installer. It provides some configuration options that can be useful, especially the `include`  and `script` options.
    
    [NsisOptions](https://www.electron.build/generated/nsisoptions)
    

# Learning NSIS

I’m collecting here all the examples I’m using for learning:

[https://github.com/mapra99/nsis-examples](https://github.com/mapra99/nsis-examples)

- Windows Registry: The Windows Registry is a database operated by Windows, which contains OS configurations and some values set by the software installed in the system.
    
    [Registro de Windows - Wikipedia, la enciclopedia libre](https://es.wikipedia.org/wiki/Registro_de_Windows)
    

## Learning plan

[Simple tutorials](https://nsis.sourceforge.io/Simple_tutorials)

[Adding custom installer pages](https://nsis.sourceforge.io/Adding_custom_installer_pages)

[Using HM NIS Edit to create custom pages](https://nsis.sourceforge.io/Using_HM_NIS_Edit_to_create_custom_pages)

[Add uninstall information to Add/Remove Programs](https://nsis.sourceforge.io/Add_uninstall_information_to_Add/Remove_Programs)

[Embedding other installers](https://nsis.sourceforge.io/Embedding_other_installers)

[InstallOptions The Usage of NOTIFY Flag](https://nsis.sourceforge.io/InstallOptions_The_Usage_of_NOTIFY_Flag)

[Install Options 2 Tutorial](https://nsis.sourceforge.io/Install_Options_2_Tutorial)

[Reading and Writing the Registry - NSIS makes it easy](https://nsis.sourceforge.io/Reading_and_Writing_the_Registry_-_NSIS_makes_it_easy)

[Scheduled Tasks](https://nsis.sourceforge.io/Scheduled_Tasks)

[Invoking NSIS run-time commands on compile-time](https://nsis.sourceforge.io/Invoking_NSIS_run-time_commands_on_compile-time)

[NSIS Beyond a Traditional Installation](https://nsis.sourceforge.io/NSIS_Beyond_a_Traditional_Installation)

[NSIS Beyond a Traditional Installation II](https://nsis.sourceforge.io/NSIS_Beyond_a_Traditional_Installation_II)

[NSIS Installation Protection](https://nsis.sourceforge.io/NSIS_Installation_Protection)

[Best practices](https://nsis.sourceforge.io/Best_practices)

[Using !packhdr](https://nsis.sourceforge.io/Using_!packhdr)

# Implementation Plan

We need a custom installer that takes care of:

- Install ruby if not installed
    - Use the windows registry to see if ruby 3 is installed. If not, install it by using [https://rubyinstaller.org/](https://rubyinstaller.org/)
- Install the structuraid API as a service running in the background
- Install the electron desktop app

# Open Questions

- Can we open other installers from NSIS?
    
    [Embedding other installers](https://nsis.sourceforge.io/Embedding_other_installers)
    
- How do services work in Windows? How can we set up a rails API as a background service?
- How can we set up a start screen on the NSIS installer?
- How can we specify an install directory on NSIS?
- Do we need multiple `Section`s in NSIS?
- How do we register the program on the Control Panel?
    
    [Add uninstall information to Add/Remove Programs](https://nsis.sourceforge.io/Add_uninstall_information_to_Add/Remove_Programs)
    
- How do we copy all the files in the installation directory?
- How do we add Publisher details and other metadata?
    
![signal-2023-01-11-233139](https://user-images.githubusercontent.com/27536621/235348929-9d15b504-430b-4fcd-8ce6-f72c74fa9005.jpeg)
    
Testing this IDE which has a setup wizzard to create a typical installation NSIS script that can be edited

[HM NIS Edit: A Free NSIS Editor/IDE](https://hmne.sourceforge.net/index.php#Download)