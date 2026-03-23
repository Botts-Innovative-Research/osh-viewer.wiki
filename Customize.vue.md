## Overview
This file is the Vue component for the customization step of the Visualization Wizard. This is where the visualization name and other customizations are configured.

## `NameControl`
Every visualization is required to have a name and will have a default name generated and edited with the `NameControl` component. This could be based on a specific selected property or from the `generateVizName()` helper function, which generates a name combining the visualization type and a specific role's datastream name. It can be configured with the following optional props:
```
/* NameControl.vue */
const props = defineProps<{
  role?: string;  // Role to use with generateVizName function
  defaultName?: string; // Default value
}>();
```

## Creating New Customization Inputs
If developing a new visualization type that requires new customization inputs, create a new input component following [this guide](https://github.com/Botts-Innovative-Research/osh-viewer/wiki/Creating-New-Customization-Inputs).

## Input Validation
Input validation for the customization step is handled by the `useComponentValidation` hook with defined `VisualizationComponentEmits` emits.
```
const emit = defineEmits<VisualizationComponentEmits>()
useComponentValidation(valid, emit) // Assume valid = computed boolean of validation state
```

## Example `Customize.vue`
Below is the `Customize.vue` for the `LoB` visualization:
```
<script setup lang="ts">
import IconControl from '../../viz-components/customizations/IconControl.vue';
import LineColorControl from '../../viz-components/customizations/LineColorControl.vue';
import WeightControl from '../../viz-components/customizations/WeightControl.vue';
import OpacityControl from '../../viz-components/customizations/OpacityControl.vue';
import DistanceKmControl from '../../viz-components/customizations/DistanceKmControl.vue';
import NameControl from '../../viz-components/customizations/NameControl.vue';
import { VisualizationComponentEmits } from '../../VisualizationRegistry';
import { computed, ref } from 'vue';
import { useComponentValidation } from '../../shared/helpers';

// Validation: Name cannot be empty
const emit = defineEmits<VisualizationComponentEmits>()
const nameValid = ref<boolean>(false)
const valid = computed(() => {
  return nameValid.value
})
useComponentValidation(valid, emit)

</script>

<template>
	<name-control role="origin" v-model:valid="nameValid"></name-control>
	<icon-control></icon-control>
	<line-color-control></line-color-control>
	<weight-control></weight-control>
	<opacity-control></opacity-control>
	<distance-km-control></distance-km-control>
</template>

```