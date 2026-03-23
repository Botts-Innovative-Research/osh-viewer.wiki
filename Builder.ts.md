## Overview
The `Builder.ts` file for a visualization contains the `build()` function that is called when the wizard is submitted.

## `build()`
1. `AggregateDatastreams()` and `AggregateControlstreams()` to filter out unused systems/datastreams/controlstreams and restructure by stream ID
2. Call the `CreateProps` function corresponding to the visualization type (e.g. `CreateChartViewProps`), build the required `VisualizationComponents`
3. Create a new `OSHVisualization` using the visualization ID, name, aggregated streams, etc.
4. Add the `VisualizationComponents` to the visualization
5. Save the `WizardConfig` to the visualization (used for edit visualization)
6. Push visualization to the `VisualizationStore`

## `CreateVisualizationViewProps()`
In this function, the following items need to be created for the `VisualizationComponents`:
```
export interface VisualizationComponents {
  dataSource: ISweApiDataSourceProperties[];
  dataLayer: VisualizationLayerProperties | null;
  dataView: VisualizationViewProperties | null;
  controlstream?: ISweApiControlStreamProperties[]; // Optional controlstream for visualization
}
```

### `ISweApiDataSourceProperties` and `ISweApiControlStreamProperties`
```
export interface DataSourceProperties {
  endpointUrl: string;
  tls: boolean;
  protocol: string;
  startTime?: string;
  endTime?: string;
  mode: string;
  responseFormat: string;
  connectorOpts: { username: string; password: string };
  id: string; // ID to use for SweApi
  properties: {
    // Role: property pair
    // Ex: "location": { property: "loc" }
    [key: string]: any;
  };
}
export interface ISweApiDataSourceProperties extends DataSourceProperties {
  resource: string;
}
export interface ISweApiControlStreamProperties extends DataSourceProperties {}
```

### `VisualizationLayerProperties`
This is specific to the visualization type and can be found in `src/lib/VisualizationHelpers.ts`.
For new visualization types, extended `VisualizationLayerProperties` interfaces should be added here.
```
export interface DataLayerProperties {
  name: string;
}
export type VisualizationLayerProperties =
  | DataLayerProperties
  | ICurveLayerProperties
  | IVideoLayerProperties
  | IPointMarkerLayerProperties
  | ILineOfBearingLayerProperties;
```

### `VisualizationViewProperties`
This is specific to the visualization type and can be found in `src/lib/VisualizationHelpers.ts`.
For new visualization types, extended `VisualizationViewProperties` interfaces should be added here.
```
export interface DataViewProperties {
  container: string;
  css: string;
  layers: DataLayerProperties[] | null;
}
export type VisualizationViewProperties =
  | IChartViewProperties
  | IVideoViewProperties
  | IMapViewProperties;
```

## Example `Builder.ts`
Below is the `Builder.ts` for the `Chart` visualization:
```
export default function build() {
  console.log('Building Chart Visualization...');
  const vizwizStore = useVizWizStore();
  const visualizationStore = useVisualizationStore();

  // Aggregate datastreams from vizwizStore
  const datastreams = AggregateDatastreams();

  const chartResult = CreateChartViewProps(
    datastreams,
    vizwizStore.visualizationCustomizationOptions
  );
  const visualizationComponents: VisualizationComponents = {
    dataSource: chartResult.vizDatasources,
    dataLayer: chartResult.curveLayer,
    dataView: chartResult.chartView,
  };

  const newViz: OSHVisualization = new OSHVisualization(
    vizwizStore.id,
    vizwizStore.visualizationCustomizationOptions.name,
    'chart',
    ChartDescriptor.viewLocation,
    getUsedDatastreams()
  );
  newViz.setVisualizationComponents(visualizationComponents);
  newViz.setWizardConfig(vizwizStore.getWizardConfig()); // Save wizard state in visualization
  visualizationStore.addVisualization(newViz);
  console.log('Created Chart Visualization:', newViz);
}

export function CreateChartViewProps(datastreams: { [key: string]: any }, visOptions: any) {
  const vizwizStore = useVizWizStore();
  const datastreamStore = useDataStreamStore();

  // Create datasources, layer, and view
  const vizDatasources: ISweApiDataSourceProperties[] = [];
  let curveLayer: ICurveLayerProperties = {
    name: vizwizStore.dsConfig['y'].label + (vizwizStore.dsConfig['y'].uom ? ` (${vizwizStore.dsConfig['y'].uom})` : '') || 'Y-Axis Data',
    maxValues: 1000,
    lineColor: visOptions.lineColor || '#FF0000',
    backgroundColor: visOptions.backgroundColor || '#FFFFFF',
    fill: true,
    getCurveId: (rec: any, timestamp: any) => '2',
    xLabel: vizwizStore.dsConfig['x'].label != null ? vizwizStore.dsConfig['x'].label : 'X-Axis Data',
    yLabel: vizwizStore.dsConfig['y'].label + (vizwizStore.dsConfig['y'].uom ? ` (${vizwizStore.dsConfig['y'].uom})` : '') || 'Y-Axis Data',
    getValues: (rec: any, timestamp: any) => {
      return {
        x: rec[vizwizStore.dsConfig['x'].property || rec.timestamp],
        y: rec[vizwizStore.dsConfig['y'].property || ''],
      }
    },
  }
  
  let chartView: IChartViewProperties = {
    container: `chart-container-${randomUUID()}`,
    css: 'chart-view',
    layers: [curveLayer],
    datasetOptions: { tension: 0.2 },
    refreshRate: 1000,
  }

  for (const [dsId, entry] of Object.entries(datastreams)) {
    const properties = BuildRoleProperty(entry);

    const currentOSHDatastream = datastreamStore.getDataStreamsById([dsId]);
    const currentDataSource: ISweApiDataSourceProperties = {
      endpointUrl: currentOSHDatastream[0].datastream.networkProperties.endpointUrl,
      resource: `/datastreams/${dsId}/observations`,
      tls: currentOSHDatastream[0].datastream.networkProperties.tls,
      protocol: 'ws',
      startTime: 'now',
      endTime: '2125-08-01T00:00:00Z',
      mode: Mode.REAL_TIME,
      responseFormat: 'application/swe+json',
      id: randomUUID(),
      properties: properties,
      connectorOpts: {
        username: currentOSHDatastream[0].datastream.networkProperties.connectorOpts.username,
        password: currentOSHDatastream[0].datastream.networkProperties.connectorOpts.password
      }
    };
    vizDatasources.push(currentDataSource);
  }

  console.log('Created ChartViewProps:', {vizDatasources, curveLayer, chartView});

  return {
    vizDatasources,
    curveLayer,
    chartView,
  };
}
```

