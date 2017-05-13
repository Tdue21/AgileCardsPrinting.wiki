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

[Back](Install) | [Up](Home) | [Next](Usage)

[vs2017]: https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15#
[plugin]: https://marketplace.visualstudio.com/items?itemName=SqlReportingServices.MicrosoftRdlcReportDesignerforVisualStudio-18001