## Installation

### With Cocoapods

The Usabilla SDK is currently served through Cocoapods.

Include `pod 'UsabillaFeedbackSDK', :git => 'https://github.com/usabilla/usabilla-l4a-ios-sdk.git'` in your Pod file and run `pod install` to install the SDK.

### Manually

Clone this repository and copy the content of the folder FeedbackSDK (header files, static library and assets catalog) in your project.
Please manually add the following dependencies to your project if not already using it:
- [MBProgressHUD](https://github.com/jdg/MBProgressHUD)

Make sure to add `-ObjC` under *other linker flags* in your **Build settings**



## In the code

* Include `Feedback-SDK.h` in your ViewController header file.
* If you want, you can take an optional screenshot of the current view wherever you feel is appropriate with `UIImage *image = [self.view usa_screenshot];`
* Launch the SDK using

```
 [USAFeedbackController controllerWithScreenshot:image appID:@"YOUR APP ID" 
                                                 delegate:self 
                                                 response:^(USAFeedbackController *controller) {
           UINavigationController *navigation = [[UINavigationController alloc]
                                                initWithRootViewController:controller];
          [self presentViewController:navigation animated:YES completion:nil];
 }];
```


### Screenshot
You can take a screenshot of the view currently being displayed using 

 `UIImage *image = [self.view usa_screenshot];`   

You can then pass that screenshot, or any other image, to the feedback form to be reported alongside the rest of the feedback data using

` [USAFeedbackController controllerWithScreenshot:image...]`

You can also pass `nil ` as argument if you don't wish to provide any image.

## Cancel button
If you want to show a Cancel button to allow users to easily go back to your app use:
`controller.showsCancelButton = YES;`