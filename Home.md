Welcome to the com.castsoftware.uc.oneclick wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

OneClick allows for an MRI and/or Highlight analysis with minimal human involvement. To start, place the application source code in the designated delivery folder, where OneClick will:
* Conduct thorough code examination:
  * Extract all archive files located in the delivery folder.
  * Exclude non-source code files or directories.
  * Produce a comprehensive discovery report.
* Prepare the sanitized source code for MRI analysis.
* Execute a CAST Highlight Analysis:
  * Set up the application in Highlight.
  * Perform the analysis.
  * Upload the findings.
* Provide console and log status for user review.

In the last year, it has become evident that OneClick excels at conducting Highlight analysis, especially when multiple applications are under review. It has been updated to facilitate installation, incorporating the newest Highlight tools. However, this update has not yet been applied to MRI; it will be included in the upcoming version.