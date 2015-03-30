## New Project ##

When creating a new project you can select Wicket Framework to automatically download all needed libraries. Use `[Configure]` button to change version or remove unwanted libraries.

![NewProject](../wiki/images/NewProject.png)

## Manual Setup ##

Just select module in project tree and choose `[Add Framework Support...]` from context menu or

open `[Project Structure]`, select `Modules` or `Facets` and add Wicket Facet.

![AddFacet](../wiki/images/AddFacet.png)

Hint: if there are missing wicket libraries after adding Facet, just use `[Fix...]` to download them

## Facet Detection ##

If you open an existing project WicketForge automatically detects Facet and offers to add it.

![FrameworkDetection](../wiki/images/FrameworkDetection.png)

Note: at least one markup file with namespace <u><code>xmlns:wicket</code></u> is needed for detection.

## Facet Configuration ##

![FacetConfiguration](../wiki/images/FacetConfiguration.png)

If you have additional resource paths (outside modules sources/resources) you can add it to facet configuration.