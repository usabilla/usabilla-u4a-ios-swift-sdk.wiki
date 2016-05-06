It is possible to invite the user to leave a review of your application in the App Store.
This invitation will only be showed if:
* The user gave a positive rating (4-5 / 5) the Usabilla feedback form.
* You have set the App Store's App Id of the app you wish to review in the USAFeedbackController.
* You have enabled the feature (default is disabled)


To set the app Id you can use   
```
UsabillaFeedbackForm.redirectToAppStore = true
UsabillaFeedbackForm.appStoreId = "412984y21"

```  
before the form is initialized.   

You have to specify the app id omitting the initial "id", leaving only the numerical part.