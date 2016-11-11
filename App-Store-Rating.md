It is possible to invite the user to leave a review of your application in the App Store.
This invitation will only be showed if:
* The user gave a positive rating (4-5 / 5) in the Usabilla feedback form.
* You have set the appStoreId property in the UsabillaFeedbackForm.
* You have enabled the feature in the Usabilla web interface, in the advanced edit settings of the form (default is disabled)


To set the app Id you can use   
```
UsabillaFeedbackForm.appStoreId = "412984y21"

```  
before the form is initialised.   

You have to specify the app id omitting the initial "id", leaving only the numerical part.