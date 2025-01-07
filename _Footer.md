# Release Notes
## Version 1.1.4 Release Notes - January 7, 2025
* Correct installation issues

## Version 1.1.3 Release Notes - December 24, 2024
* Run multiple CLOC processes simultaneously
* Run multiple Highlight analysis processes simultaneously
* Rework console display to be more user friendly
* Add Highlight CLI as part of the OneClick Installation process 
 
## Version 1.0.11 Release Notes - June 28, 2024
* Installation Improvements
* Added execution vs working folders
* Merged AIP and HL Staging folder into one for both
* Bug Fixes

## Version 1.0.5-beta Release Notes - May 30, 2024
* Improvements in installation
* Updated Templates
* Bug Fixes

## Version 1.0.4 Release Notes - May 15, 2024
### Enhancements:
* OneClick logs are revised to provide discovery information as the process continues to discover and run application analysis.
* Categorized logs into sections and standardized them to include tags for information, warning, and error messages.

## Version 1.0.3 Release Notes - December 15, 2023
### Enhancements:
* Don't prompt for missing analysis configuration items when ending the process before analysis 
* Improved user experience during application setup 
* Add warning message if no supported technologies remain after cleanup  

### Bug Fixes
* For new installations, validate existence of base folder, create if required. 
* Configuration - Java Home not being set correctly
* Highlight - Correct URL to allow it to work with both REST API and CLI
 

## Version 1.0.2 Release Notes - November 16, 2023

### Enhancements:
* Added CoffeeScript to ListOfTechnologies.csv
* Introduced the CAST profiler

### Bug Fixes:
* Resolved an issue in the EdgeV2 application where it was previously unable to detect SQL artifacts in single-application scenarios
* Enhanced sqlDiscovery by adding a filename column

## Version 0.2.4 Release Notes - October 4, 2023
### Enhancements
* Installation has been expanded to allow for any drive
* CLOC excel sheet number formatting 
* Show progress with each step
* Health factors removed from Technical Overview table
* All generated excel sheets column widths are set to match text size
    * Minimum width of 15 characters
    * Maximum width of 150 characters
* Report template added to GitHub 
  
### Bug Fixes
* Check for configuration files, if not there add questions to discovery report
* ISO 5055 compliance report is generated in % compliance instead of grade

## Version 0.2.3 Release Notes - August 31, 2023
### Application discovery
* Expanded unzip capabilities to include .tar, gztar, bztar, and tgz files
* To optimize the running of CLOC in a Windows environment, utilize the subst function to create a temporary drive, which avoids the long path issue while running CLOC. 
* In windows environment, use subst to create a temporary drive to shorten the file name length while running CLOC 
* Expand cleanup to support regular expression in the file and folder cleanup lists 
* Enhanced discovery report
    * Adjusted lines of code output to render as KLoc, or MLoc
    * Corrected Technolgy count mismatch
    * Corrected SQL count mismatch 
  
### Analysis
* Corrected HL-WORK folder not always being created issue
* Create application if it does not exist in Highlight
* Corrected - skip analysis if already marked as done

### Reporting
* Corrected - report not always running issue 
* Corrected general formatting issues
* Added Green Impact Slide 

<u>Note: Report templates are curently not include in the extend package, please contact NKA</u>


## Version 0.2.2 Release Notes - June 7, 2023
* Interactive installation - Improvements
* Create application in Highlight
* Source Code Discovery Formatting
* Bug Fixes

## Version 0.2.1 Release Notes - April 25, 2023
* Interactive installation
* Bug Fixes

## Version 0.2.0 Release Notes
* First release in March 2023