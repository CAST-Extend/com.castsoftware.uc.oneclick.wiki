Welcome to the com.castsoftware.uc.oneclick wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# What is OneClick
OneClick is a powerful automation tool for running a full due diligence assessment for multiple applications. Its range of capabilities includes locating the code, performing CAST MRI and Highlight Analyses, and generating a comprehensive Due Diligence Assessment Report.

This includes:

1. Code discovery
1. Run CAST MRI Analysis
1. Run CAST Highlight Analysis
1. Generate Due Diligence Assessment Report

Note:
> Alterations to AIP Council Version 2 and the Integrated Dashboard have caused the Assessment Report Generator to no longer operate with the Intgrated Dashboard. To bypass this issue, you should switch to the Standalone Dashboard.

# OneClick Installation
## Prerequisites

Running OneClick requires access to:
* AIP Console – version 1.28 or higher
* Highlight – version 5.4.70 or higher
* AIP Dashboard REST API – version 2.9.1 or higher
* Cast Storage System (CSS) – version 4 or higher
* Python – version 3.10

In addition, it requires the installation and location of CAST Imaging Console and Highlight automation tools. These tools are available either on the CAST Extend website or Highlight portal.

# OneClick Installation Guide
This guide will walk you through the installation process for the OneClick extension from the CAST Extend website. The steps below will help you set up the OneClick tool on your system.

## Prerequisites
Before you begin, please make sure you have the following:
* Downloaded the OneClick extension from the CAST Extend website.
* A zip extraction tool installed on your system.

## Installation Step

### 1. Download and Extract
Download the OneClick extension from the CAST Extend website. Once downloaded, extract the contents of the nugget file into a folder using a zip extraction tool.

### 2. Run pre_install.bat as Administrator
Right-click on the pre_install.bat file and select "Run as administrator". This script will take care of the required Python installation and adding the Python command to the system path.

### 3. Run install.bat
Run the install.bat file. This script will handle the following tasks:
* Create the necessary base folders needed for the OneClick tool. The base folder location will hold all files used and/or created by the OneClick tool.
* Set up a virtual environment for the OneClick tool.
* Launch the global configuration prompt.
The global configuration prompt will guide you through the configuration process of the OneClick tool.

### 4. Complete the Configuration
Follow the prompts in the global configuration to set up the OneClick tool according to your preferences. This configuration step is important to ensure the tool works correctly.

Once you have completed these steps, the OneClick extension will be installed and ready to use on your system.


# Command Line Arguments
<a name="configuration"></a>

OneClick has two types of arguments, config and run. The first is used to configure the global and/or project configuration files. The second to run discovery, analyses, and reporting.

```
oneClick config [-p <project name>] 
		or
oneClick run -p <project name>
```

# Global Configuration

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

<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.3** and above, and will be also in future versions.

<a name="expect"></a>
# Expected results

1. Code discovery
1. Run CAST MRI Analysis
1. Run CAST Highlight Analysis
1. Generate Due Diligence Assessment Report

<a name="KnownIssues"></a>
# Known issues

- None

<a name="Limitations"></a>
# Limitations and potential enhancements

- None


