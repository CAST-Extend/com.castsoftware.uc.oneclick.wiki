# Prerequisites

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


