Default and xml based files are supported.
Note: Your module need to have Wicket facet configured.

## Create ##

Use Intension to create Properties file on existing Page or Panel. To use them, click on the class name in the source file you're editing and the intention popup will appear.

![CreatePropertiesIntension](../wiki/images/CreatePropertiesIntension.png)

Hint: you can also use IDEA shortcut `[ALT][ENTER]` to show popup.

## Completion ##

When editing in a message context, you may use code completion to fill property.

![CodeCompletionProperty](../wiki/images/CodeCompletionProperty.png)

Note: This works for `<wicket:message key="...">` and `ResourceModel`, `StringResourceModel`

## Extract ##

You can select text and choose `Extract Text to Properties...` from context menu to extract it into a property file (creates a new property file if it doesn't exist).

![ExtractProperties](../wiki/images/ExtractProperties.png)