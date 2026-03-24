## Overview
Once an `OSHVisualization` has been created and added to the `VisualizationStore`, it needs to be rendered in the proper location. Each `OSHVisualization` contains a `viewLocation` property that defines where it should be rendered:
```
/**
 * Define the location where the visualization should be rendered
 * - 'panel': should be rendered in the side panel
 * - 'map': should be rendered on the map
 * - 'multi': not tied to a specific location
 */
export type ViewLocation = 'panel' | 'map' | 'multi';
```

## `panel` ViewLocation
`panel` ViewLocation visualizations are rendered in the "Visualizations" tab of the viewer. There, it will display as its own collapsible panel with "Edit" and "Delete" options.

Follow the [Panel Visualizations](https://github.com/Botts-Innovative-Research/osh-viewer/wiki/Panel-Visualizations) guide on how to render new `panel` visualizations.

<img width="449" height="281" alt="image" src="https://github.com/user-attachments/assets/5d783ea1-37cd-4018-82fa-4bb5e43a23f9" />

> Example `panel` visualization (type `Chart`) in the "Visualizations" tab

## `map` ViewLocation
`map` ViewLocation visualizations are rendered on the map component of the viewer. There, it will display as an icon with a label and other configured customization properties. In addition, all `map` visualizations appear in a list in the "Visualizations" tab. Each visualization item has "Toggle Visibility", "Edit", and "Delete" options. Clicking on the list item will also fly-to the visualization's location.

Follow the [Map Visualizations](https://github.com/Botts-Innovative-Research/osh-viewer/wiki/Map-Visualizations) guide on how to render new `map` visualizations.

<img width="256" height="271" alt="image" src="https://github.com/user-attachments/assets/fdb2e1d9-2915-44db-a692-40c559ff1943" />

> Example `map` visualization (type `Pointmarker`) on the map component

<img width="455" height="169" alt="image" src="https://github.com/user-attachments/assets/54d0e69d-ec48-4c5f-9c3d-9183f1f0a72e" />

> Example `map` visualization (type `Pointmarker`) listed in the "Visualizations" tab

## `multi` ViewLocation
`multi` ViewLocation visualizations are not tied to one specific rendering location. For example, the `GeoPTZ` visualization type has a `multi` ViewLocation as it renders a Pointmarker object on click, but also renders a custom `GeoPTZ` Controller component in the "Visualizations" tab. Each visualization item has "Edit" and "Delete" options.

Follow the [Multi Visualizations](https://github.com/Botts-Innovative-Research/osh-viewer/wiki/Multi-Visualizations) guide on how to render new `multi` visualizations.

<img width="170" height="170" alt="image" src="https://github.com/user-attachments/assets/88cc7289-c9e0-41d5-95b9-f394e5b68cbf" />

> Example `multi` visualization (type `GeoPTZ`) on the map component

<img width="451" height="465" alt="image" src="https://github.com/user-attachments/assets/3c3650af-5946-472e-bea1-7c33829f7e36" />

> Example `multi` visualization (type `GeoPTZ`) listed in the "Visualizations" tab

