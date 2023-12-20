# Command Line Arguments
<a name="configuration"></a>

OneClick has two types of arguments, config and run. The first is used to configure the global and/or project configuration files. The second to run discovery, analyses, and reporting.

```
oneClick config [-p <project name>] 
		or
oneClick run -p <project name>
```

# Creating a New Project
Starting a new project? Create a folder within the DELIVER folder and label it according to the project's description. In this folder, you should also make sub-folders to represent each application within the project. Afterward, add the relevant project source code to each of these sub-folders. Remember that applications can always be added to an existing project.

![Graphical user interface, application Description automatically generated](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.oneclick/main/media/a8a164e65148353b0e8f8253f432fd80.png)

## Running OneClick
The OneClick.bat file, located in the Base folder, is the key to executing OneClick. This batch requires two parameters “run” and "-p" which designates the project to be scanned.  In a single step, the three phases of operation, Discovery, Analysis, and Reporting, are conducted. Initially, a high-level examination of the application is conducted to determine its total size and contents and provide the user with a comprehensive report. Subsequently, the use of Cast Highlight and MRI is employed for further deep analysis. In conclusion, an extensive assessment report is produced.
```
oneClick run -p <project name> [--start {Analysis,Report}] [--end {Discovery,Analysis,Report}] 
```



