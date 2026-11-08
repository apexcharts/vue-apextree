# vue-apextree

Vue 3 wrapper for [ApexTree](https://github.com/apexcharts/apextree) - a JavaScript library for creating organizational and hierarchical charts.

<img width="811" alt="ApexTree Example" src="https://github.com/apexcharts/tree/assets/17950663/e09212ec-6322-4c68-ac12-9afc524d2abd">

## Installation

```bash
npm install vue-apextree apextree
```

> **Note:** `apextree` is a peer dependency and must be installed alongside `vue-apextree`.

## Basic Usage

```vue
<script setup lang="ts">
import { ApexTreeChart } from 'vue-apextree';
import type { NestedNode } from 'vue-apextree';

const data: NestedNode = {
  id: '1',
  name: 'CEO',
  children: [
    {
      id: '2',
      name: 'CTO',
      children: [
        { id: '3', name: 'Dev Lead', children: [] },
        { id: '4', name: 'QA Lead', children: [] },
      ],
    },
    {
      id: '5',
      name: 'CFO',
      children: [],
    },
  ],
};
</script>

<template>
  <ApexTreeChart
    :data="data"
    :options="{ width: 800, height: 600, direction: 'top', nodeWidth: 120, nodeHeight: 80 }"
  />
</template>
```

## Setting License Key

If you have a commercial license, set it once at app initialization:

```ts
// main.ts
import { setApexTreeLicense } from 'vue-apextree';

setApexTreeLicense('your-license-key');
```

## Props

| Prop | Type | Required | Description |
|------|------|----------|-------------|
| `data` | `NestedNode` | Yes | Root node of the tree hierarchy |
| `options` | `Partial<TreeOptions>` | No | All chart configuration options (see below) |
| `class` | `string` | No | CSS class applied to the container `<div>` |
| `style` | `CSSProperties` | No | Inline styles applied to the container `<div>` |

### options

All fields map directly to [`TreeOptions`](https://github.com/apexcharts/apextree) from the core library — no re-definition in the wrapper. Pass any subset as a plain object; unset fields fall back to core defaults.

**Layout**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `direction` | `'top' \| 'bottom' \| 'left' \| 'right'` | `'top'` | Direction the tree grows from the root |
| `width` | `number \| string` | `'100%'` | Canvas width (number = px, string = CSS value) |
| `height` | `number \| string` | `'auto'` | Canvas height |
| `siblingSpacing` | `number` | `50` | Horizontal gap between sibling nodes in pixels |
| `childrenSpacing` | `number` | `50` | Vertical gap between a parent and its children in pixels |
| `groupLeafNodes` | `boolean` | `false` | Stack leaf nodes vertically instead of spreading them |
| `enableToolbar` | `boolean` | `false` | Show the zoom/pan/export toolbar |
| `enableAnimation` | `boolean` | `true` | Animate expand/collapse transitions |
| `canvasStyle` | `string` | `''` | Arbitrary CSS injected onto the SVG container |
| `containerClassName` | `string` | `'root'` | CSS class on the SVG container element |

**Nodes**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `nodeWidth` | `number` | `50` | Node width in pixels |
| `nodeHeight` | `number` | `30` | Node height in pixels |
| `nodeTemplate` | `(content: string) => string` | — | Custom HTML string rendered inside each node |
| `contentKey` | `string` | `'name'` | Key in node data used as the display label |
| `nodeStyle` | `string` | `''` | Inline CSS applied to each node element |
| `nodeClassName` | `string` | `'apextree-node'` | CSS class on each node element |
| `nodeBGColor` | `string` | `'#FFFFFF'` | Default node background color |
| `nodeBGColorHover` | `string` | `'#FFFFFF'` | Node background color on hover |
| `borderWidth` | `number` | `1` | Node border width in pixels |
| `borderStyle` | `string` | `'solid'` | Node border style |
| `borderRadius` | `string` | `'5px'` | Node border radius |
| `borderColor` | `string` | `'#BCBCBC'` | Node border color |
| `borderColorHover` | `string` | `'#5C6BC0'` | Node border color on hover |
| `highlightOnHover` | `boolean` | `true` | Highlight hovered node and its edges |
| `enableExpandCollapse` | `boolean` | `true` | Show expand/collapse buttons on nodes |
| `expandCollapseButtonBGColor` | `string` | `'#FFFFFF'` | Expand/collapse button background color |
| `expandCollapseButtonBorderColor` | `string` | `'#BCBCBC'` | Expand/collapse button border color |

**Edges**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `edgeWidth` | `number` | `1` | Edge stroke width in pixels |
| `edgeColor` | `string` | `'#A1A1A1'` | Edge color |
| `edgeColorHover` | `string` | `'#5C6BC0'` | Edge color on hover |

**Font**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `fontSize` | `string` | `'14px'` | Font size for node text |
| `fontFamily` | `string` | — | Font family for node text |
| `fontWeight` | `string` | `'400'` | Font weight for node text |
| `fontColor` | `string` | `'#000000'` | Font color for node text |

**Tooltip**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `enableTooltip` | `boolean` | `false` | Show tooltip on node hover |
| `tooltipTemplate` | `(content: string) => string` | — | Custom HTML for tooltip content |
| `tooltipBGColor` | `string` | `'#FFFFFF'` | Tooltip background color |
| `tooltipBorderColor` | `string` | `'#BCBCBC'` | Tooltip border color |
| `tooltipFontColor` | `string` | `'#000000'` | Tooltip font color |
| `tooltipFontSize` | `string` | `'12px'` | Tooltip font size |
| `tooltipPadding` | `number` | `8` | Tooltip inner padding in pixels |
| `tooltipOffset` | `number` | `10` | Distance between tooltip and cursor in pixels |
| `tooltipMinWidth` | `number` | `100` | Tooltip minimum width in pixels |
| `tooltipMaxWidth` | `number` | — | Tooltip maximum width in pixels |

**Theming**

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `designSystem` | `boolean` | `true` | Follow the page's design system (see [Using with Ignite UI](#using-with-ignite-ui)) |
| `tokens` | `boolean` | `true` | Read the `--apx-*` family tokens and the design system |

## Events

| Event | Payload | Description |
|-------|---------|-------------|
| `node-click` | `unknown` | Emitted when a node is clicked. The payload is the raw node data object. |

> `onNodeClick` is intentionally excluded from `options` — use the `@node-click` emit instead.

```vue
<script setup lang="ts">
import { ApexTreeChart } from 'vue-apextree';

const handleNodeClick = (node: unknown) => {
  console.log('Node clicked:', node);
};
</script>

<template>
  <ApexTreeChart :data="data" @node-click="handleNodeClick" />
</template>
```

## Exposed Methods

Access imperative methods via a template ref:

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { ApexTreeChart } from 'vue-apextree';
import type { ApexTreeExpose } from 'vue-apextree';

const treeRef = ref<ApexTreeExpose | null>(null);
</script>

<template>
  <ApexTreeChart ref="treeRef" :data="data" />
  <button @click="treeRef?.changeLayout('left')">Rotate</button>
  <button @click="treeRef?.fitScreen()">Fit Screen</button>
  <button @click="treeRef?.collapse('node-id')">Collapse</button>
  <button @click="treeRef?.expand('node-id')">Expand</button>
</template>
```

Conveniences for the common verbs. Anything not listed is reachable through
`getGraph()`, which returns the fully typed graph instance.

| Method | Signature | Description |
|--------|-----------|-------------|
| `changeLayout` | `(direction?: TreeDirection) => void` | Change tree grow direction |
| `collapse` | `(nodeId: string) => void` | Collapse a node by id |
| `expand` | `(nodeId: string) => void` | Expand a node by id |
| `fitScreen` | `() => void` | Fit the tree to the container |
| `updateData` | `(data: NestedNode) => void` | Reconcile a new dataset with animation |
| `expandAll` | `() => void` | Expand every node |
| `collapseAll` | `() => void` | Collapse every node |
| `expandToDepth` | `(depth: number) => void` | Expand down to a given depth |
| `focus` | `(nodeId: string) => void` | Spotlight a node's lineage and subtree |
| `clearFocus` | `() => void` | Clear the spotlight |
| `setActivePath` | `(nodeIds: string[]) => void` | Flow an animated dash along the lineage |
| `clearActivePath` | `() => void` | Clear the active path |
| `toggleCard` | `(nodeId: string) => void` | Expand or collapse a node's card in place |
| `zoom` | `(factor: number) => void` | Zoom relative to the current scale |
| `centerOnNode` | `(nodeId: string) => void` | Center the camera on a node |
| `refreshTokens` | `() => void` | Re-read the theme tokens and repaint (`apextree >= 2.3.0`) |
| `getGraph` | `() => GraphInstance \| null` | Get the underlying graph instance |

Everything from `updateData` down requires `apextree >= 2.0.0`.

`getGraph()` is typed off the core `apextree` you have installed, so it also covers
`expandSubtree`, `collapseSubtree`, `expandCard`, `collapseCard`,
`setExpandedCards`, `getExpandedCards`, `getFocusedNodeId`, `getActivePath`,
`setSelection`, `getSelection`, `clearSelection`, `getRootNodeId` and `getNodeLabel`.

## Animated data updates

Changing the `data` prop reconciles the new dataset into the live tree rather than
rebuilding it: surviving nodes spring to their new positions, new ids grow in, and
departed ones retract. Collapse state, selection, focus and expanded cards all
survive the update.

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { ApexTreeChart } from 'vue-apextree';

const data = ref(q1);
</script>

<template>
  <button @click="data = q2">Next quarter</button>
  <ApexTreeChart :data="data" :options="{ direction: 'top' }" />
</template>
```

This needs `apextree >= 2.0.0`. On an older core the component falls back to the
previous behavior and rebuilds the chart.

Changing `options` still rebuilds the instance, since options are read at
construction. Keep `options` stable if you update `data` frequently.

## Using with Ignite UI

From ApexTree 2.3.0, trees can follow the Ignite UI theme on the page: text,
borders, the accent, the font, surfaces, light or dark. It is an add-on that ships
in the core `apextree` package. Import it once, in `main.ts` or anywhere before
the first tree renders:

```ts
import 'apextree/ignite-ui';
```

Without a bundler, load `apextree.ignite-ui.min.js` with a script tag, before or
after `apextree.min.js`. Without the add-on the `--ig-*` tokens are ignored, with
no error; the `--apx-*` tokens work either way.

When several layers set the same thing, the highest one wins:

| Rank | Source |
|------|--------|
| 1 | An option you pass in `options` |
| 2 | An `--apex-tree-*` CSS variable |
| 3 | An `--apx-*` family token |
| 4 | The named or registered `theme` |
| 5 | The Ignite UI `--ig-*` tokens |
| 6 | The built-in defaults |

Leave `theme` unset to follow a design system that declares a dark variant;
naming a theme pins it.

To turn it off for one tree, pass `designSystem: false` (the `--apx-*` tokens
still apply) or `tokens: false` (neither the `--apx-*` tokens nor the design
system are read):

```vue
<ApexTreeChart :data="data" :options="{ designSystem: false }" />
```

The tree reads its tokens on every render. After a stylesheet swap (an Ignite UI
light/dark switch, say), or when the add-on loads after the first render, call
`refreshTokens()` on the template ref. Nodes, expanded cards, selection, focus and
the active path are kept:

```ts
themeLink.onload = () => treeRef.value?.refreshTokens();
```

If the theme's font is a web font that finishes loading after the first render,
the tree is drawn with the fallback font until then; call `refreshTokens()` once it
has loaded:

```ts
document.fonts.ready.then(() => treeRef.value?.refreshTokens());
```

## Custom Node Templates

```vue
<script setup lang="ts">
import { ApexTreeChart } from 'vue-apextree';
import type { NestedNode } from 'vue-apextree';

interface PersonData {
  title: string;
  imageURL: string;
}

const data: NestedNode<PersonData> = {
  id: '1',
  name: 'Alice',
  data: { title: 'CEO', imageURL: '/alice.png' },
  children: [],
};

const nodeTemplate = (content: string): string => {
  const person = JSON.parse(content) as PersonData;
  return `
    <div style="display:flex;flex-direction:column;align-items:center;height:100%;">
      <img src="${person.imageURL}" style="width:50px;height:50px;border-radius:50%;" />
      <div style="font-weight:bold;">${person.title}</div>
    </div>
  `;
};
</script>

<template>
  <ApexTreeChart
    :data="data"
    :options="{ contentKey: 'data', nodeWidth: 150, nodeHeight: 100, nodeTemplate }"
  />
</template>
```

## Reactivity

The component updates automatically when `data` or `options` change. A `data`
change is reconciled with animation (see [Animated data
updates](#animated-data-updates)); an `options` change rebuilds the instance.

```vue
<script setup lang="ts">
import { ref } from 'vue';
import { ApexTreeChart } from 'vue-apextree';
import type { NestedNode } from 'vue-apextree';

const data = ref<NestedNode>({
  id: '1',
  name: 'Root',
  children: [],
});

const addChild = () => {
  data.value = {
    ...data.value,
    children: [
      ...data.value.children,
      { id: String(Date.now()), name: 'New Node', children: [] },
    ],
  };
};
</script>

<template>
  <button @click="addChild">Add Child</button>
  <ApexTreeChart :data="data" />
</template>
```

## Data Structure

```ts
import type { NestedNode } from 'vue-apextree';

// plain tree (no custom data)
const tree: NestedNode = {
  id: 'root',
  name: 'CEO',
  children: [
    { id: 'vp1', name: 'VP Engineering', children: [] },
    { id: 'vp2', name: 'VP Sales', children: [] },
  ],
};

// typed custom data payload
interface Employee {
  department: string;
  headcount: number;
}

const typedTree: NestedNode<Employee> = {
  id: 'root',
  name: 'CEO',
  data: { department: 'Executive', headcount: 1 },
  children: [],
};
```

Per-node visual overrides are set via the `options` field on each `NestedNode`:

```ts
const node: NestedNode = {
  id: 'highlighted',
  name: 'Special Node',
  children: [],
  options: {
    nodeBGColor: '#E8F5E9',
    borderColor: '#43A047',
    fontColor: '#1B5E20',
  },
};
```

## TypeScript Support

```ts
import type {
  ApexTreeProps,
  ApexTreeExpose,
  GraphInstance,
  NestedNode,
  TreeOptions,
  TreeDirection,
} from 'vue-apextree';
```

`TreeOptions` and `NestedNode` are re-exported directly from the core `apextree` package — no local re-definition, so types stay in sync automatically with core releases.

## License

vue-apextree bundles ApexTree, which is included in the **Pro** plan and above. See [LICENSE](./LICENSE.md) for details.

- **There is no free tier for ApexTree.** The $2M threshold that makes some Apex products free does not apply to it: a Pro license is required whatever your financial resources, by companies, individuals, non-profits and educators alike.
- Without a valid license key ApexTree renders with a trial watermark, which is for evaluation only.
- One license key works across every Apex product, so a customer of one does not buy a second for another.

## Links

- [ApexTree Documentation](https://github.com/apexcharts/apextree)
- [ApexCharts](https://apexcharts.com)
- [License Information](https://apexcharts.com/license)

## Development

### Running the Demo

The package includes a demo app showcasing various features:

```bash
# clone the repo
git clone https://github.com/apexcharts/vue-apextree.git
cd vue-apextree

# install dependencies
npm install
cd demo && npm install && cd ..

# build the library
npm run build

# run the demo
npm run demo
```

Then open http://localhost:5173 to see the examples.

### Available Scripts

- `npm run build` - Build the library
- `npm run dev` - Build in watch mode
- `npm run typecheck` - Run TypeScript type checking
- `npm run demo` - Run the demo app
- `npm run demo:build` - Build the demo app
