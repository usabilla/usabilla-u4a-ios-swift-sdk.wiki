You can pass along custom variables that will be attached to the feedback users send.
Custom variables are held in a dictionary.

After you have initialised your controller, you can easily set custom variables using
```
var customVariables: [String : AnyObject] = [:]
customVariables["user"] = "Mario"
customVariables["age"] = 10
```

You can create one beforehand or on the fly, as shown in the example, and its content will be reported and displayed in the Usabilla web interface.

To make sure the variables are properly displayed in the web interface it is advised to keep the dictionary object fairly simple and to not nest more than one object into another.


