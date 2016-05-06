##Color groups

All the elements of the feedback form have been divided in groups based on their role in the interface.
Changing a group color will affect all the elements of said group.

The groups are and the element they affect are:

1. **Primary text color**: Changes the color of all the main text in the form, such as titles, user input and icon colors.
2. **Header color**: Changes the color of the action bar and the footer.
3. **Header text color**: Changes the color of the text displayed on the element with a Header color background.
4. **Accent color**: Changes the color of interactive or otherwise important components like sliders, checkboxes and buttons.
5. **Text on accent color**: Changes the color of the text displayed over elements with Accent color background, such as selected buttons.
6. **Hint color**: Changes the color of hint elements such as placeholders and text boxes.
7. **Error color:** Changes the color that highlights fields containing errors.
8. **Background color**: Changes the color of the background.

The following image displays an example of how the elements are grouped.

[[Images/wikiapp.jpg]]

## Changing the colors
All the colors can be changed setting the `UsabillaThemeConfigurator` object.  
In `viewDidLoad` get the shared instance of `UsabillaThemeConfigurator` and set the properties you wish.

You can change these colors wherever you want and the feedback form will update accordingly the next time it is launched.

```
override func viewDidLoad() {
    super.viewDidLoad()
    
    let configurator =  UsabillaThemeConfigurator.sharedInstance
    configurator.primaryTextColor = UIColor.greenColor()
    configurator.headerColor = UIColor.redColor()
    configurator.headerTextColor = UIColor.whiteColor()
    
}
```

Keep in mind that the object holding the theme configuration is shared between all instances, therefore it is not possible to customize two form differently at the same time.
If you wish to do so, switch back and forth between two set of customization methods before displaying the form.

## Status bar color
You can specify the color of the status bar by setting the statusBarColor with a `UIBarStyle`.    

`UsabillaThemeConfigurator.sharedInstance.statusBarColor = UIStatusBarStyle.LightContent`