**Custom localization is available from version 1.6.5**    
For all the text that is not customizable in the web interface, you can provide your own translation using a .string localized file inside your application.

### String file contents
If you want to provide your own translation, you need to override **all** the keys in the default .string file.


The default file with the keys and the default text is the following:
```
//Default usabilla english localisation
"usa_field_placeholder" = "Tap to edit";
"usa_thank_you_dialog_more_feedback" = "Give more feedback";
"usa_thank_you_dialog_done" = "Return to App";
"usa_fix_errors" = "Please check the fields marked in red";
"usa_fix_errors_ok" = "OK";
"usa_remove_feedback_dialog" = "Are you sure you want to remove the screenshot from your feedback?";
"usa_remove_feedback_dialog_remove" = "Remove";
"usa_remove_feedback_dialog_cancel" = "No";
```

Failure to override a key will display the key itself instead as the text.

### Setting the .string file in the SDK

If you want to use your custom .string file, you can do so by calling

`    [USAFeedbackController setLocalizationFile:@"your_localization_file_name"];
`

With the name of your file, without the .string extension.