It is possible to change the font of the feedback form setting the property `customFont` of the `UsabillaThemeConfigurator` object.

Since the SDK uses also the bold and italic version of the font, it is recommended to use a file containing the whole font family when setting a custom font.
If that is not the case, the SDK will use the default system font for the italic and bold phrases.


```
let config = UsabillaThemeConfigurator()
config.customFont= UIFont(name: "Helvetica-LightOblique", size: 20)

```