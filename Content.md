Note: Your module need to have Wicket facet configured.

## Highlight ##

The wicket id of components and in html files are highlighted.

![HighlightJava](../wiki/images/HighlightJava.png)

![HighlightMarkup](../wiki/images/HighlightMarkup.png)

Hint: You can change color and style of highlight (or even disable) at `Settings > Editor > Colors & Fonts > Wicket`.

## Navigation ##

With `[CTRL][CLICK]` or `[CTRL][B]`<sup>1</sup> over the wicket id you can navigate to corresponding `wicket:id` in markup and vice versa.

<sup>1) Mac OS `[CMD][CLICK]` or `[CMD][B]`</sup>

![GotoReference](../wiki/images/GotoReference.png)

## Structure Dialog ##

Use `[ALT][SHIFT][F12]`<sup>1</sup> to popup Wicket structure of the current file for quick navigation.

<sup>1) Mac OS `[CTRL][SHIFT][F12]`</sup>

![StructureDialog](../wiki/images/StructureDialog.png)

## Completion ##

When editing a Wicket class or markup, you may use code completion to fill wicket id.

![CodeCompletionJava](../wiki/images/CodeCompletionJava.png)

Note: WicketForge analyzes component hierarchy of class/markup and offers only corresponding wicket id's. Components need to be already added to a parent container before WicketForge can offer code completion.

## Inspections ##

Inspections analyze java and markup, informing you of unresolvable wicket id's.

![ReferenceProblem](../wiki/images/ReferenceProblem.png)

Hint: Change severity (or even disable) at `Settings > Inspections > Wicket`.

Limitations: There are some kind of implementations where WicketForge is not able to resolve wicket id. In such cases you can use `Supress for statement` to hide these warning.

## Component Factory Methods ##

WicketForge analyzes class/markup to build component hierarchy (for references between class/markup, code completion etc..). This works for most cases, except for Component Factory Methods.

Factory Example:
```java
	protected void onInitialize() {
		myPanel.add(newNameEditor("firstName"));
	}

	protected abstract TextField newNameEditor(String id);
```

In this case WicketForge cannot resolve 'firstName' component and you get a "Wicket id reference problem". You can suppress this warning or mark 'newNameEditor' method with `com.googlecode.wicketforge.annotations.ComponentFactory` annotation.

```java
	protected void onInitialize() {
		myPanel.add(newNameEditor("firstName"));
	}

	@ComponentFactory
	protected abstract TextField newNameEditor(String id);
```

Now WicketForge recognize this method as Component Factory Method and builds component hierarchy. Hint: you can use 'Show Intention Actions' (`[ALT][ENTER]`) to add @ComponentFactory annotation.

You will need this annotation in your compile classpath to build your project. The annotation is in a separate jar and you can download from [search.maven.org](http://search.maven.org/#search%7Cga%7C1%7Ca%3A%22wicketforge-annotations%22) or use this dependency in your maven project:

```xml
	<dependency>
		<groupId>com.googlecode.wicketforge</groupId>
		<artifactId>wicketforge-annotations</artifactId>
		<version>1.0</version>
		<optional>true</optional>
	</dependency>
```

Hint: If you can't use this dependency or you don't want to have this annotation in your sources you can still use IDEA's [External Annotations](http://www.jetbrains.com/idea/webhelp/using-external-annotations.html).

Remember: This Annotation is only for WicketForge to recognize Component Factory Methods during development. It's not needed by Wicket in any way. See also [#121](../issues/121).