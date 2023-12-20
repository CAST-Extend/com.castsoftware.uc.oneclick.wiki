Running oneClick requires access to the CAST Imaging Console tools, Highlight portal toolset, and Imaging Dashboard REST API. This information is stored in the OneClick global configuration file, *\<base folder location\>/.oneclick/config.json*. When a new project is created, the global configuration is included in the project configuration file. The following sections describes how to configure the global configuration file.

## Imaging Console

OneClick has been tested using both 1.x and 2.x Enterprise version of AIP Console. The AIP Console integration tools is used to access the Console which can be downloaded:

-   [Console Enterprise Edition](https://extend.castsoftware.com/#/extension?id=com.castsoftware.aip.console&version=1.28.2-funcrel)
-   [AIP Console integration tools](https://extend.castsoftware.com/#/extension?id=com.castsoftware.uc.aip.console.tools&version=1.0.1)

Make sure the integration tools and AIP Console version matches. After both are installed update the common configuration file:

```
oneClick config -b <base location> [-p <project name>] --consoleURL=http:\\<server>\ --consoleKey=<console-key> --consoleCLI=<console-integration-tool-location> --enable-security-assessment <true> --blueprint <true>
```

| Parameter                    | Description                                                                                      | Default Value                                                                                                                                        |
|------------------------------|--------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| --consoleURL                 | The URL of AIP Console                                                                           |                                                                                                                                                      |
| --consoleKey                 | The console key provides access to the AIP Console and is retrieved from the user profile.       | ![Graphical user interface, text, application, chat or text message Description automatically generated](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.oneclick/main/media/f9d987571d6ba95cc1be2dce08915052.png) |
| --consoleCLI                 | The absolute location of the “aip-console-cli.jar” included with *AIP Console integration tools* |                                                                                                                                                      |
| --enable-security-assessment | This is a Boolean parameter, if set to true the analysis will be run with security turned on.    | True                                                                                                                                                 |
| --blueprint                  | This is a Boolean parameter, if set to true the analysis will be run in full blueprint mode.     | True                                                                                                                                                 |

## Highlight

To run Highlight scans and upload them to the portal, both the Agent and CLI tool must be installed. They can be downloaded from the Application Scans page in the Highlight portal. ![Graphical user interface, text, application, email Description automatically generated](m[edia](https://raw.githubusercontent.com/CAST-Extend/com.castsoftware.uc.oneclick/main/media/655e6bf3ea23051dcde0c76e0df1410b.png)

```
oneClick config [-p <project name>] --hlURL=<portal-url> --hlUser=<username> --hlPassword=<password> --hlInstance=<Instance-ID> --hlCLI=<CLI-location> --HLPerlInstallDir=<agent-location>/strawberry/perl> --HLAnalyzerDir=<agent-location>/perl
```

| Parameter        | Description                                              | Default Value |
|------------------|----------------------------------------------------------|---------------|
| --hlURL          | The Highlight portal URL hlUser User Id                  |               |
| --hlPassword     | Password                                                 |               |
| --hlCLI Absolute | folder location for the Highlight command line interface |               |
| --HLAgent        | Absolute folder location for the Highlight agent         |               |

## Dashboard Rest API

The AIP Rest API is part of the Health and Engineering Portal (HDED) installation and is used to generate the assessment report. There are two distinct portal versions Standalone and Integrated and OneClick will work with both. The OneClick configuration is as follows:

```
oneClick config [-p <project name>] --aipURL <URL> --aipUser <username> --aipPassword <password>
```

| Parameter     | Description               | Default Value |
|---------------|---------------------------|---------------|
| --aipURL      | The Imaging dashboard URL |               |
| --aipUser     | User Id                   | admin         |
| --aipPassword | Password                  | admin         |

## Other

```
oneClick config [-p <project name>] [--java_home <java>] --report_template <template> [cloc_version <cloc-1.96.exe>]
```

| Parameter       | Description                                                                                                                                                    | Default Value |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| java_home       | Location of the java installation. This parameter can be omitted if the java bin folder is already part the system path.                                       |               |
| report_template | The absolute location of the assessment report template.                                                                                                       |               |
| cloc_version    | The cloc executable is located in the scripts folder and is set by default to cloc-1.96.exe. A new executable name can be added here to override this version. |               |
