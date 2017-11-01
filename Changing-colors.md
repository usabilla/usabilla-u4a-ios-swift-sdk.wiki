## Color groups

All the elements of the feedback form have been divided in groups based on their role in the interface.
Changing a group color will affect all the elements of said group.

The groups are and the element they affect are:


1. **Title color**: Changes the color of all the question titles and headers.
2. **Accent color**: Changes the color of interactive or otherwise important components like sliders and checkboxes.
3. **Text color**: Changes the color of the general text, such as user input, paragraphs, checkbox options etc.
4. **Validation message color:** The color that highlights fields which are either required and left blank or incorrectly filled.
5. **Background color**: Changes the color of the background.
6. **Text on accent color**: The color of the text displayed over elements in accent color, such as selected buttons and checkmarks in checkboxes.

The following image displays an example of how the elements are grouped.

[[Images/colors_apps_wiki_ios1@2x.png]]
[[Images/colors_apps_wiki_ios2@2x.png]]

## Changing the colors
The best way to change the colors is to use the colors picker in the advanced configuration panel, in the Usabilla web interface.

All the colors can also be changed setting a `UsabillaThemeConfigurator` object.
The object can be created and configured at any time, and it must be passed to the form as a parameter in `UsabillaFeedbackForm.loadFeedbackForm()`

Keep in mind that the colors set on the web will override those set in the SDK.

You can change these colors wherever you want and the feedback form will update accordingly the next time it is launched.

```
override func viewDidLoad() {
    super.viewDidLoad()
    
    let configurator =  UsabillaThemeConfigurator()
    configurator.primaryTextColor = UIColor.greenColor()
    configurator.headerColor = UIColor.redColor()
    configurator.headerTextColor = UIColor.whiteColor()
    UsabillaFeedbackForm.loadFeedbackForm("FORMID", screenshot: nil, customVariables: nil, themeConfig: configurator)
}
```

## Status bar color
You can specify the color of the status bar by setting the statusBarColor with a `UIStatusBarStyle`.    

`configurator.statusBarColor = .default`

To make this configuration work, you will also have to set, in your info.plist file, a new key named `View controller-based status bar appearance` to NO