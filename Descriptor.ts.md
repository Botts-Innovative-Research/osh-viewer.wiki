## Overview
This file contains "metadata" regarding the visualization type which allows it to be connected to the Visualization Wizard.

## Structure
Each Descriptor contains the following items:
* `VisualizationDescriptor` - main descriptor object for the visualization type to be included in the `VisualizationRegistry`.
* `VisualizationFormComponent` - for each step to create a visualization (`Config.vue`, `Customize.vue`, etc.), this defines properties of the step Vue component

### `VisualizationDescriptor` Interface
```
/**
 * Define the structure of a visualization descriptor
 * - label: Display name of the visualization (e.g. 'Chart', 'GeoPTZ', etc.)
 * - id: Unique identifier for the visualization (e.g. 'chart', 'geoPtz', etc.)
 * - icon: Material Design Icon name (e.g. 'mdi-chart-line', 'mdi-map-marker', etc.)
 * - viewLocation: Where the visualization should be rendered (ViewLocation type)
 * - description: Short description of the visualization as helper text in the UI
 * - formComponents: Array of form components to render in the visualization wizard
 * - builder: Async function that imports the visualization's Builder.ts, which contains a default export build() to construct the visualization
 * - requireCs: Optional boolean flag to indicate if the visualization requires a controlstream
 */
export interface VisualizationDescriptor {
  label: string;
  id: string;
  icon: string;
  viewLocation: ViewLocation;
  description: string;
  formComponents: VisualizationFormComponent[];
  builder: () => Promise<{default: VisualizationBuilderModule}>;
  requireCs?: boolean; // Optional flag to indicate if the visualization requires a controlstream
}
```

### `VisualizationFormComponent` Interface
```
/**
 * Define the structure of a visualization form step component
 * - id: unique identifier for the form step (e.g. 'chart-config', 'chart-customize', etc.)
 * - label: title of the form step (e.g. 'Configure Chart Properties', 'Customize Chart', etc.)
 * - short: short label for stepper header (e.g., Configure, Customize, etc.)
 * - component: the Vue component to render for this form step
 */
export interface VisualizationFormComponent {
  id: string; // Standard: kebab-case, starting with visualization type (___-config, ___-customize, etc.)
  label: string;  // Standard: Title Case, starting with verbal action (Configure ___ Properties, Customize ___, etc.)
  short: string;  // Standard: Title Case, concise, no verbal action (Configure, Customize, etc.)
  component: Component | null;  // Vue component to render for this form step
}
```

### Misc. Interfaces
```
/**
 * Define the structure of a visualization builder module
 * File must include a default export: build() => void;
 */
export type VisualizationBuilderModule = () => void;
```
```
/**
 * Define the location where the visualization should be rendered
 * - 'panel': should be rendered in the side panel
 * - 'map': should be rendered on the map
 * - 'multi': not tied to a specific location
 */
export type ViewLocation = 'panel' | 'map' | 'multi';
```


## Example `Descriptor.ts`
Below is the `Descriptor.ts` for the `Chart` visualization:
```
export const ConfigComponent: VisualizationFormComponent = {
  id: 'chart-config',
  label: 'Configure Chart Properties',
  short: 'Configure',
  component: defineAsyncComponent(
    () => import('@/components/menus/visualization-wizard/visualizations/chart/Config.vue')
  ),
}

export const CustomizeComponent: VisualizationFormComponent = {
  id: 'chart-customize',
  label: 'Customize Chart',
  short: 'Customize',
  component: defineAsyncComponent(
    () => import('@/components/menus/visualization-wizard/visualizations/chart/Customize.vue')
  ),
}

export const ChartDescriptor: VisualizationDescriptor = {
  label: 'Chart',
  id: 'chart',
  icon: 'mdi-chart-line',
  viewLocation: 'panel',
  description: 'Visualize data as a chart.',
  formComponents: [
    ConfigComponent,
    CustomizeComponent,
  ],
  builder: () => import('@/components/menus/visualization-wizard/visualizations/chart/Builder'),
}
```