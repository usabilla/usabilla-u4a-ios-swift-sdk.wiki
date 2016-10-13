## Installation

### With Cocoapods

Include `use_frameworks!` and `pod 'UsabillaFeedbackForm', '~> 2.1'` in your Pod file and run `pod install` to install the SDK.


## How to get started

### On the web
- Create a new app on your [Usabilla](https://app.usabilla.com/member/) Live for Apps section.
- Copy the AppId from the app you wish to use in your SDK.


### In your App

- Include `import UsabillaFeedbackForm` in your ViewController.
- Save the AppId you created on the web on a local variable.
- If you want, you can take an optional screenshot of the current view wherever you feel is appropriate with `let image = UsabillaFeedbackForm.takeScreenshot(self.view)`
- Implement the `UsabillaFeedbackFormDelegate` protocol in your ViewController and set your ViewController as the SDK's delegate
- Launch the form with `UsabillaFeedbackForm.loadFeedbackForm`



Here is a working example:
```
class ViewController: UIViewController, UsabillaFeedbackFormDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()

        UsabillaFeedbackForm.delegate = self
        let image = UsabillaFeedbackForm.takeScreenshot(self.view)
        let customVariables = ["customer":"gigio", "number" : 1]

        UsabillaFeedbackForm.loadFeedbackForm("appId", screenshot: image, customVariables: customVariables)
    }

    
    func feedbackFormLoadedCorrectly(form: UINavigationController, active: Bool) {
        presentViewController(form, animated: true, completion: nil)
    }
    
    func feedbackFormLoadedIncorrectly(backupForm: UINavigationController) {
        presentViewController(backupForm, animated: true, completion: nil)
    }

}
```

Pass `nil` as the `screenshot` parameter if you don't want to have a screenshot of the current view

### Custom Screenshot & Sensitive Informations

Instead of taking the screenshot using the `UsabillaFeedbackForm.takeScreenshot()` method, you can provide any image you wish by passing it as the `image` parameter when calling `UsabillaFeedbackForm.loadFeedbackForm()`


This will allow you to hide any user sensitive or private information by, for example, taking the screenshot yourself, removing all unwanted information and submitting the censored version.

## Optional buttons
### Cancel button
If you want to show a Cancel button to allow users to easily go back to your app use:
`UsabillaFeedbackForm.showCancelButton = true`

### Give more feedback buttons
If the user is not redirected to the app store, you can prompt him to restart the form to leave additional feedback.
This behaviour is disabled by default and can be enabled setting 
`UsabillaFeedbackForm.hideGiveMoreFeedback = false`