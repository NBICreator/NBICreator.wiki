# Description
Variables make it easier to create a generic, reusable template.  
  
All variables are available in any text field, but some have a more specific use than others.

## OS Version
The following variables separate each part of the source OS version into their own variable.

| Variable     | Description             | Example Value |
|:-------------|:------------------------|:--------------|
| %OSVERSION%  | Source OS Version       | 10.9.5        |
| %OSMAJOR%    | Source OS Major Version | 10            |
| %OSMINOR%    | Source OS Minor Version | 9             |
| %OSPATCH%    | Source OS Patch Version | 5             |
| %OSBUILD%    | Source OS Build Version | 13F34         |

## Index
These variables are intended to be used in the NetBoot Image Index field.

| Variable     | Description                                    | Example Value |
|:-------------|:-----------------------------------------------|:--------------|
| %COUNTER%    | Counter that increments for each NBI you build | 1             |
| %OSINDEX%    | An index created from current OS version       | 1095          |

You can change the counter value in the application preferences.

## Application
These variables contain the current version of the application that's used to create the NBI.

| Variable     | Description  | Example Value |
|:-------------|:-------------|:--------------|
| %DSVERSION%  | Version of DeployStudio Admin used to create NBI | 1.6.15 |
| %SIUVERSION% | Version of System Image Utility used to create NBI | 10.10.3 |

## Date
This is a special variable as you can configure the date formatting in the application preferences.

| Variable     | Description  | Example Value |
|:-------------|:-------------|:--------------|
| %DATE%       | Current date | 2015-01-01    |

The application uses `NSDateFormatter`'s `-setDateFormat:` method to format the date.  
The method uses the format patterns from the [Unicode Technical Standard #35](http://www.unicode.org/reports/tr35/tr35-31/tr35-dates.html#Date_Format_Patterns).  
  
### Date Format Examples:
All examples will display their values for the date: February 28, 2015

| Format string | Example Value |
|:--------------|:--------------|
| yyyy-MM-dd    | 2015-02-28    |
| yyMMdd        | 150228        |
| MM/dd/yyyy    | 02/28/2015    |
| dd MMM, yyyy  | 02 feb, 2015  |