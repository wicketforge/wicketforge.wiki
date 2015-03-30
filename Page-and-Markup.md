Note: Your module need to have Wicket facet configured.

## Create ##

### Create new Page, Panel ###

In project tree select `[New]` from context menu

![NewWicketPage](../wiki/images/NewWicketPage.png)

![CreateWicketPage](../wiki/images/CreateWicketPage.png)

### Create Markup ###

Use Intension to create Markup on existing Page or Panel. To use them, click on the class name in the source file you're editing and the intention popup will appear.

![CreateMarkupIntention](../wiki/images/CreateMarkupIntention.png)

Hint: you can also use IDEA shortcut `[ALT][ENTER]` to show popup.

## Navigation ##

Use `[ALT][SHIFT][W]`<sup>1</sup> or context menu `[Wicket Java Markup Toggle]` to toggle between Java and Markup file. In case there is no Markup file for this class, WicketForge ask to create one.

<sup> 1) Mac OS `[CTRL][SHIFT][W]`</sup>

![ToggleAction](../wiki/images/ToggleAction.png)

You can also `[CLICK]` the Form Icon in gutter to navigate from Java to Markup and vice versa.

## Markup Templates ##

You can edit Markup File Templates in `Settings > File Templates > Java EE > Wicket`.

![FileTemplate](../wiki/images/FileTemplate.png)

## Bind Markup ##

Per default Wicket loads the markup from same package, where the java file is.

Example:
  * /src/com/foo/HomePage.java
  * /src/com/foo/HomePage.html

If you change this behaviour (ex: by implementing your own resource loader), maybe WicketForge will no longer be able to find corresponding markup.

Example: you put all html files into same directory (without packages)

  * /src/markup/HomePage.html

In such cases you can manually bind a markup to its class. To do this, just add a comment with `wicketforge-bind:` and the classname into markup like:

> `<!--wicketforge-bind:com.foo.HomePage-->`

Remember: Wicket does nothing with this comment (it won't find this markup if you don't change how resources are loaded). See also [#140](../issues/140).
