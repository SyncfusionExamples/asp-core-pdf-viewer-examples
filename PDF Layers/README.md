# ASP.NET Core Razor Pages: PDF Layer Management

## Files

- `Index.cshtml` replaces `Pages/Index.cshtml` in your existing ASP.NET Core Razor Pages application.
- `wwwroot/layered-document.pdf` must be provided separately. It must contain actual optional content groups (OCGs).

## Setup

1. Back up your existing `Pages/Index.cshtml` (which currently demonstrates form-field formatting).
2. Copy the supplied `Index.cshtml` to `Pages/Index.cshtml`.
3. Place your layered PDF at `wwwroot/layered-document.pdf`.
4. Keep your existing `Pages/Index.cshtml.cs` with its `IndexModel` class and existing Syncfusion tag-helper registration in `Pages/_ViewImports.cshtml`.
5. Ensure your shared layout includes the Syncfusion EJ2 scripts, styles, and script manager, as already required for your existing PDF Viewer tag helper.
6. Update your ASP.NET Core Syncfusion package and EJ2 client-side assets to a compatible version supporting the layer API. This sample sets `resourceUrl` to `35.2.17`; your existing `31.2.2` asset path is replaced.
7. Run your application and open the home page.

## Features

- List and select top-level PDF layer/group nodes.
- Toggle visibility and edit selected layer properties.
- Add layers and groups under a selected node.
- Move, remove, remove with content, and clear layers.
- Add a FreeText annotation associated with the selected layer.
- Download the PDF and monitor layer events.

## Important compatibility limitations

The UI and JavaScript handlers are ported from the React code supplied by the user. They assume that the loaded Syncfusion PDF Viewer exposes `layerViewModule.layerCollection`, `addLayer`, `addGroup`, `edit`, `move`, `remove`, and `clear`, and the named layer events. **These APIs, the `enableLayerView` Razor tag-helper attribute, and the `layer` FreeText association have not been independently verified in the installed ASP.NET Core version.** Check the installed server-side tag-helper metadata and matching EJ2 client version if compilation or runtime errors occur.

The sample uses `@@media` inside Razor CSS to prevent Razor from interpreting `@media` as C#.

## Test checklist before sign-off

- [ ] Razor page compiles and PDF Viewer renders.
- [ ] Layered PDF loads from `wwwroot`.
- [ ] Layer list displays real OCGs.
- [ ] Layer visibility, lock, print behavior, add/group/edit/move/remove/clear work.
- [ ] FreeText is actually assigned to the selected layer.
- [ ] Events fire with the expected argument shapes.
- [ ] Downloaded PDF preserves layer changes and annotation association.

## References

- [Syncfusion ASP.NET Core PDF Viewer navigation](https://ej2.syncfusion.com/aspnetcore/documentation/pdfviewer/navigation)
- [Syncfusion ASP.NET Core client-side resources](https://ej2.syncfusion.com/aspnetcore/documentation/getting-started/client-side-resource)
