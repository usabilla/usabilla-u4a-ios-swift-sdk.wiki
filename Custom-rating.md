## Custom Emoticons
It is possible to use custom images instead of the one provided natively in the SDK.

To do so, you must provide a list (or two, depending on what you want to achieve) of five UIImage that will be used instead of the Usabilla's default emoticons.  
The element 0 will be the lowest or leftmost item, while the 5th element will be the highest or rightmost.  
The SDK will reject the lists if one or more element are invalid.

### Provide only the selected version
You can provide only one list containing the selected version of the icons.

The images will be displayed with an alpha value of 0.5 when unselected, and with an alpha value of 1 when selected.


```
    NSMutableArray * imagesArray = [[NSMutableArray alloc] init];
    for (int i = 0; i < 5; i++){
        [imagesArray addObject:[UIImage imageNamed:@"myImage"]]; 
    }

   [USAFeedbackController setCustomEmoticons: imagesArray unselected:nil];

```

### Provide both the selected and unselected version
You can provide two lists containing the selected and the unselected version of the icons.

The icons drawable will be selected from one of the two lists according to its state.
```
    NSMutableArray * enabledArray = [[NSMutableArray alloc] init];
    NSMutableArray * disabledArray = [[NSMutableArray alloc] init];

    for (int i = 0; i < 5; i++){
        [enabledArray addObject:[UIImage imageNamed:@"myImageOn"]]; 
        [disabledArray addObject:[UIImage imageNamed:@"myImageOff"]]; 
    }

   [USAFeedbackController setCustomEmoticons: enabledArray unselected:disabledArray];

```

##Custom Stars

You can change the appearance of the star in the Star Rating by calling `setCustomStars` passing two UIImages.
The first will be the full star, the second the empty version.

Keep in mind that, in order to see a Rating Bar in your form, you must first enable it in the [Usabilla for App](https://app.usabilla.com/member/apps/) page.

```
    [USAFeedbackController setCustomStars:[UIImage imageNamed:@"starOn"] empty:[UIImage imageNamed:@"starOff"]];

```