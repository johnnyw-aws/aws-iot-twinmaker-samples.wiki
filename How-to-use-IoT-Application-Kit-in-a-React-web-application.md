This tutorial explains how to use [IoT Application Kit](https://awslabs.github.io/iot-app-kit/) (IoT AppKit) in a [React](https://react.dev/) web application.

IoT AppKit is an open-source library for building industrial IoT web applications. The library is a [collection of npm packages](https://www.npmjs.com/search?q=iot-app-kit) you install individually as needed.

## Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need:

1. An AWS Account and the necessary permissions to use IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions] to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.

1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.

1. A TwinMaker Entity. If you already have an AWS IoT TwinMaker Entity set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.

1. A React starter project. To ensure your project is properly configured for this tutorial, follow the steps detailed in [Create a basic web application with React, Typescript, and webpack](./Create-a-basic-web-application-with-React,-Typescript,-and-webpack) to create a basic React project with the required dependencies and configuration.

## Steps

**[Section 1: Build a basic IoT AppKit application](#section1)**

1. [Installing IoT AppKit packages](#step1)
1. [Creating TwinMaker history queries](#step2)
1. [Creating time series queries](#step3)
1. [Importing IoT AppKit styles](#step4)
1. [Understanding `WebglContext`](#step5)
1. [Putting it all together](#step6)

**[Section 2: Explore the IoT AppKit components](#section2)**

3. The `LineChart` component
1. The `SceneViewer` component
1. The `TimeSync` component

**[Section 3: Explore the IoT AppKit React hooks](#section3)**

7. The `useTimeSeriesData` hook

<a id="section1"></a>

### Section 1: Build a basic IoT AppKit application

In this section, you will build a basic IoT-enabled web application that visualizes data bound to a TwinMaker entity using the IoT AppKit `LineChart` React component.

<a id="step1"></a>

**1. Installing IoT AppKit packages**

Install the IoT AppKit packages required to query data from TwinMaker and visualize it using the library's React components.

```shell
npm install -S \
  @iot-app-kit/react-components \
  @iot-app-kit/scene-composer \
  @iot-app-kit/source-iottwinmaker
```

<a id="step2"></a>

**2. Creating TwinMaker history queries**

Create the TwinMaker history queries for properties on the TwinMaker entity.

```tsx
import type { TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';

const historyQueries: TwinMakerEntityHistoryQuery[] = [
  {
    componentName: 'MyComponent',
    entityId: 'MyEntity',
    properties: [
      {
        propertyName: 'MyProperty1',
      },
    ],
  },
];
```

<a id="step3"></a>

**3. Creatign time series queries**

Create time series queries from the TwinMaker entity history queries, which will be passed to the IoT AppKit visualization components.

```tsx
import { initialize } from '@iot-app-kit/source-iottwinmaker';

const { query } = initialize('__YOUR_TWINMAKER_WORKSPACE_ID__', { ... });

const timeSeriesQueries = query.timeSeriesData(historyQueries);
```

<a id="step4"></a>

**4. Importing IoT AppKit styles**

Make sure you import the IoT AppKit styles in one of your application components.

```tsx
import '@iot-app-kit/components/styles.css';
```

<a id="step5"></a>

**5. Understanding `WebglContext`**

`WebglContext` is a WebGL rendering context provider. It creates the `<canvas>` target element that IoT AppKit visualization components use to render data.

**NOTE: This component is required and should be imported and used one time as a child of your root-level component.**

```tsx
import { WebglContext } from '@iot-app-kit/react-components';

export function App() {
  return (
    <>
      <main>{ ... }</main>
      <WebglContext />
    </>
  );
}
```

<a id="step6"></a>

**6. Putting it all together**

This application will display a line chart and visualize data for the properties defined in the TwinMaker entity history queries.

Using your React starter project:

1. Install the IoT AppKit dependencies.

```shell
npm install -S \
  @iot-app-kit/react-components \
  @iot-app-kit/scene-composer \
  @iot-app-kit/source-iottwinmaker
```

2. Open `src/index.tsx`.
1. Delete the existing code.
1. Paste the following code.

```tsx
import { createRoot } from 'react-dom/client';

import type { TimeSeriesDataQuery } from '@iot-app-kit/core';
import { LineChart, WebglContext } from '@iot-app-kit/react-components';
import { initialize, type TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';

import '@iot-app-kit/react-components/styles.css';

const { query } = initialize('__YOUR_TWINMAKER_WORKSPACE_ID__', {
  awsCredentials: {
    accessKeyId: '__YOUR_AWS_ACCESS_KEY_ID__',
    expiration: __YOUR_AWS_CREDENTIALS_EXPIRATION__,
    secretAccessKey: '__YOUR_AWS_SECRET_ACCESS_KEY__',
    sessionToken: '__YOUR_AWS_SESSION_TOKEN__',
  },
  awsRegion: '__YOUR_AWS_REGION__',
});

const historyQueries: TwinMakerEntityHistoryQuery[] = [
  {
    componentName: '__YOUR_TWINMAKER_COMPONENT_NAME__',
    entityId: '__YOUR_TWINMAKER_ENTITY_ID__',
    properties: [
      {
        propertyName: '__YOUR_TWINMAKER_ENTITY_PROPERTY_NAME__',
      },
    ],
  },
];

const timeSeriesQueries: TimeSeriesDataQuery[] = query.timeSeriesData(historyQueries);

const element = document.getElementById('app');

if (element) {
  createRoot(element).render(<App />);
}

function App() {
  return (
    <>
      <main>
        <div>My Line Chart Application</div>
        <LineChart queries={timeSeriesQueries} />
      </main>
      <WebglContext />
    </>
  );
}
```

5. Update the AWS-specific values for your account and TwinMaker project.
1. Save.

<a id="section2"></a>

### Section 2: Explore the IoT AppKit components

<a id="section3"></a>

### Section 3: Explore the IoT AppKit React hooks
