# Welcome

This wiki deals with how to install, configure and use the application PrintIssueCards.

# Content
[TOC]

# Introduction

PrintIssueCards is a simple application for retrieving a list of issues from an issue tracker (currently only [Jira][jira] is supported) and present these in a printable format. 

These cards can then be printed and cut apart in order to use with any kind of physical agile board, like Scrum or Kanban. 

![The main window](images/MainView.png "The main window")

## Roadmap

These are some of the features and improvements I wish to implement, in no specific order for now. 

* Proper Installer (Issue #1).
* Replace ReportViewer with something that is more native WPF (Issue #2).
* Implement support for other Issue Trackers. 

See the [issue tracker][issues] for more issues and tasks. 

[Up](#markdown-header-welcome)

# Installation 
Grab the latest version from [here][link] and unpack it into any new folder where you can find it. 

![Zip file content](images/ZipFileContent.png)

Once unpacked, start the application _PrintIssueCards.exe_.

The first time, an error will occur: 

![First time error](images/FirstTimeError.png)

Click the _Settings_ button and configure the application. 


[Up](#markdown-header-welcome)

# Configuration
Start the application and click the Settings button. 

![Settings windows](images/SettingsView.png "The settings dialog")

* **Host Address**: The address of the Jira instance. 
* **User Id**: User id for authenticating with Jira. 
* **Password**: The user's password. 
* **Report File**: Name of the report file to use for printing. 
* **Max. Result**: Limits how many issues may be retrieved at a time. Default is **50**.
* **Custom Field 1**: Name of first custom field.
* **Custom Field 2**: Name of second custom field.
* **Custom Field 3**: Name of third custom field.
* **Custom Field 4**: Name of fourth custom field.

## Creating new Reports
The application comes with a default report, which should be usable for most. If however, this is not quite enough, it can be used to create a custom report. 

In principle, this can be done with a text editor, but I would suggest an editor that can handle .rdlc files. To my knowledge that would only be Visual Studio (E.g. [Visual Studio 2017 Community][vs2017] with this [plugin][plugin]).
If anyone has any knowledge of other editors, free or commercial, please let me know. 


[Up](#markdown-header-welcome)

# Usage

## Search for issues

There are three ways of finding issues to print. These are: 

* [Favorite Filter](Usage#markdown-header-Favorite-filter)
* [List of keys](Usage#markdown-header-List-of-keys)
* [JQL expression](Usage#markdown-header-JQL-expressions). 

### Favorite filter

The first tab on the main view will show a list of favorite filters from the user used for authenticating with Jira. 

![Filter view](images/FilterSearchView.png "The list of favorite filters")

Select a filter in the list and either double-click it, press _F5_ or click the button _Update Issue List_ at the bottom of the window. 

The preview list will now be populated with the issues matching the filter. 

### List of keys

The second tab takes a list of keys. The keys can be separated by a _space_, _semi-colon_, _comma_ or _enter_. 

![List of keys view](images/BasicSearchView.png "Enter a list of keys")

Refresh the preview list by pressing _F5_ or clicking the button _Update Issue List_ at the bottom of the window. 

### JQL expression

The third tab takes a JQL expression and uses it to retrieve an issue list. There is no spell checking, tab completion or other kind of help, so make sure the expression is correct. 

![JQL expression view](images/AdvancedSearchView.png "Enter a JQL expression")

Refresh the preview list by pressing _F5_ or clicking the button _Update Issue List_ at the bottom of the window. 

## The preview list

The preview list shows all issues that match the search, up to the maximum defined in settings. 

![Preview list](images/PreviewListView.png "A preview list of issues from the Minecraft issue tracker")

It is possible to shift-click or control-click on issues to select a sub-set. 

Once the wanted issues are selected in one way or another, it is time to produce the cards. 
Click the button _Execute_ and the issues will be presented in a preview window ready for printing or exporting to e.g. PDF. 

## Preview Window

![Preview window](images/CardPreview.png)

[Up](#markdown-header-welcome)

# Release History

## 1.0.28 - First public Release
**Release Date**: 2017-05-12

**Commit**: 3b521d9

**Release Notes**

* Support for Jira Issue Tracker.
* Select issues from favorite filter, list of keys or JQL expression. 
* Preview list of issues, and select sub-set. 
* View issue cards and then export to e.g. PDF or print out. 

[Up](#markdown-header-welcome)

[link]: https://bitbucket.org/tdue21/printissuecards/downloads/PrintIssueCards-1.0.28.zip
[jira]: https://www.atlassian.com/software/jira
[vs2017]: https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15#
[plugin]: https://marketplace.visualstudio.com/items?itemName=SqlReportingServices.MicrosoftRdlcReportDesignerforVisualStudio-18001
[issues]: https://bitbucket.org/tdue21/printissuecards/issues?status=new&status=open