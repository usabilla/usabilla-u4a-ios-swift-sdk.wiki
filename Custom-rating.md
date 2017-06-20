## Custom Emoticons
It is possible to use custom images instead of the one provided natively in the SDK.

To do so, you must provide a list (or two, depending on what you want to achieve) of five UIImage that will be used instead of the Usabilla's default emoticons.  
The element 0 will be the lowest or leftmost item, while the 5th element will be the highest or rightmost.  
At the moment, the SDK does not perform any check to make sure the lists are valid.

### Provide only the selected version
You can provide only one list containing the selected version of the icons.

The images will be displayed with an alpha value of 0.5 when unselected, and with an alpha value of 1 when selected.


```
    let a = UIImage(named: "1")!
    let b = UIImage(named: "2")!
    let c = UIImage(named: "3")!
    let d = UIImage(named: "4")!
    let e = UIImage(named: "5")!
    let themeConfig =  UsabillaThemeConfigurator()
    themeConfig.enabledEmoticons = [a,b,c,d,e]

```

### Provide both the selected and unselected version
You can provide two lists containing the selected and the unselected version of the icons.

The icons drawable will be selected from one of the two lists according to its state.
```

    let enabled = createEnabledArray()
    let disabled = createDisabledArray()

    let themeConfig =  UsabillaThemeConfigurator()
    themeConfig.enabledEmoticons = enabled
    themeConfig.disabledEmoticons = disabled

```

## Custom Stars

You can change the appearance of the star in the Star Rating by setting both fullStar and emptyStar in the UsabillaThemeConfigurator.
The first will be the full star, the second the empty version.

Keep in mind that, in order to see a Rating Bar in your form, you must first enable it in the [Usabilla for App](https://app.usabilla.com/member/apps/) page.

```
    let themeConfig =  UsabillaThemeConfigurator()
    themeConfig.fullStar = UIImage(named: "fullStar")!
    themeConfig.emptyStar = UIImage(named: "emptyStar")!

```