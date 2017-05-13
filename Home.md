# Welcome

This wiki deals with how to install, configure and use the application PrintIssueCards.

# Content
* [Introduction](Home#markdown-header-Introduction)
    * [Roadmap](Home#markdown-header-Roadmap)
    * [Release History](Home#markdown-header-Release-History)
* [Installation](Install)
* [Configuration](Config)
* [Usage]()

# Introduction

PrintIssueCards is a simple application for retrieving a list of issues from an issue tracker (currently only [Jira](https://www.atlassian.com/software/jira) is supported) and present these in a printable format. 

These cards can then be printed and cut apart in order to use with any kind of physical agile board, like Scrum or Kanban. 

![Main window](images/MainView.png "The main window")

## Roadmap

These are some of the features and improvements I wish to implement, in no specific order for now. 

* Proper Installer (Issue #1).
* Replace ReportViewer with something that is more native WPF (Issue #2).
* Implement support for other Issue Trackers. 

## Release History

### 1.0.28 - First public Release - 2017-05-12 - Commit 3b521d9
* Support for Jira Issue Tracker.
* Select issues from favorite filter, list of keys or JQL expression. 
* Preview list of issues, and select sub-set. 
* View issue cards and then export to e.g. PDF or print out. 


[Next](Install)