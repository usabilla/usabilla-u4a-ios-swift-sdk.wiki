For all the text that is not customizable in the web interface, you can provide your own translation using a .string localized file inside your application.

### String file contents
If you want to provide your own translation, you need to override **all** the keys in the default .string file.


The default file with the keys and the default text is the following:
```
//Default usabilla english localisation
"usa_more_feedback" = "Give more feedback";
"usa_invite_rate_app_store" = "Rate on the App Store";
"usa_form_continue_button" = "Next";
"usa_form_close_button" = "Close";
"usa_form_required_field_error" = "Please check this field";
"usa_screnshot_placeholder" = "Add screenshot";

```

Failure to override a key will display the key itself instead as the text.

### Setting the .string file in the SDK

If you want to use your custom .string file, you can do so by calling

`    UsabillaFeedbackForm.localizedStringFile = "your_localization_file_name"
`

With the name of your file, without the .string extension.