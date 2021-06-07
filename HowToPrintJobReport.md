# Customize the single Print Job Report

You can create a PrintJob Report for a single PrintJob. Open a PrintJob from the "Print Job History" - Tab and press "Report".

The Report is created with the OctoPrint build in Template Engine Jinja2 (https://jinja.palletsprojects.com/en/3.0.x/templates/)

## Download the default template
In the plugin settings you can download the currently assigned Report-Template (or reset to the default template, if your custom template is not working)

You can customize the Template and upload the change Template again.

## Changing the content

Your can do whatever you want!

The default template contains css for some paper sized (see https://github.com/cognitom/paper-css).
Inside of the ```article``` element you can layout your report. If you need a second page, just add a second ```section``` element. 

### Rendering
The rendering engine use the template plus a template-context to generate the html output.
Output of a field value could be done like this
```
<h1>Filename: {{printJobModel.fileName}}</h1>
``` 

### Template Context

You have full access of the "injected" Python-Objects (like [PrintJobModel.py](https://github.com/OllisGit/OctoPrint-PrintJobHistory/blob/master/octoprint_PrintJobHistory/models/PrintJobModel.py))

Overview of the Template-Context


# Default Single Report
TODO Screenshot