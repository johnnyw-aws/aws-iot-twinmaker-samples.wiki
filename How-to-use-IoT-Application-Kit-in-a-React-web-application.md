This tutorial explains how to use [IoT Application Kit](https://awslabs.github.io/iot-app-kit/) (IoT AppKit) in a [React](https://react.dev/) web application.

IoT AppKit is an open-source library that offers a variety of React components and a TwinMaker data source specifically developed to enable your IoT and digital twin applications.

# Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need:

1. An AWS Account and the necessary permissions to use IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions] to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.

1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.

1. A TwinMaker Entity. If you already have an AWS IoT TwinMaker Entity set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.

1. Minimum versions of Node.js, npm, and an IDE or simple code editor installed.
    - [Node.js 16+](https://nodejs.org). **npm recommends using a Node version manager, e.g. [nvm](https://github.com/nvm-sh/nvm) to install Node.js and npm.**
    - [npm 8+](https://www.npmjs.com/). npm is automatically installed when you install Node.js or a Node.js version manager.
    - An IDE or code editor of your choice, e.g. [AWS Cloud9](https://console.aws.amazon.com/cloud9) or [Visual Studio Code](https://code.visualstudio.com/).

1. A React starter project. To ensure your project is properly configured for this tutorial, follow the instructions in the [Create a basic web application with React, Typescript, and webpack](./Create-a-basic-web-application-with-React,-Typescript,-and-webpack) tutorial to create a basic React project with the required dependencies and configuration.

# Topics

**[Topic 1: Build a basic IoT AppKit application](#section1)**

- [Installing IoT AppKit packages](#step1)
- [Creating a TwinMaker history query](#step2)
- [Creating a time series query](#step3)
- [Importing IoT AppKit styles](#step4)
- [Understanding `WebglContext`](#step5)
- [Putting it all together](#step6)

**[Topic 2: IoT AppKit components](#section2)**

- The `StatusTimeline` component
- The `SceneViewer` component
- The `TimeSync` component

**[Topic 3: IoT AppKit React hooks](#section3)**

- The `useTimeSeriesData` hook

<a id="section1"></a>

## Topic 1: Build a basic IoT AppKit application 

In this section, you will learn about implementing IoT AppKit and build a basic IoT-enabled web application to visualize TwinMaker entity data using the `LineChart` React component.

<a id="step1"></a>

### Installing IoT AppKit packages

IoT AppKit is a [collection of npm packages](https://www.npmjs.com/search?q=iot-app-kit) you install individually as needed based on your application requirements.

```shell
npm install -S \
  @iot-app-kit/react-components \
  @iot-app-kit/scene-composer \
  @iot-app-kit/source-iottwinmaker
```

<a id="step2"></a>

### Creating a TwinMaker history query

You create a TwinMaker entity history query by defining an object of type `TwinMakerEntityHistoryQuery` that specifies one or more properties of a TwinMaker entity that you wish to query for latest and historical values.

```tsx
import type { TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';

const historyQuery: TwinMakerEntityHistoryQuery = {
  componentName: 'MyComponent',
  entityId: 'MyEntity',
  properties: [
    {
      propertyName: 'MyProperty',
    },
  ],
};
```

<a id="step3"></a>

### Creating a time series query

You create a time series query by passing a TwinMaker entity history query to the `query` module's `timeSeriesData` method. A time series query is the type of query provided to IoT AppKit visualization components. 

```tsx
import { initialize } from '@iot-app-kit/source-iottwinmaker';

const { query } = initialize('__YOUR_TWINMAKER_WORKSPACE_ID__', { ... });

const timeSeriesQuery = query.timeSeriesData(historyQuery);
```

<a id="step4"></a>

### Importing IoT AppKit styles

So your charts look and behave as expected, you should import the IoT AppKit styles in one of your application components.

```tsx
import '@iot-app-kit/components/styles.css';
```

<a id="step5"></a>

### Understanding `WebglContext`

`WebglContext` is a WebGL context provider. It creates the `<canvas>` target element that IoT AppKit visualization components use to render time series data.

**NOTE: This component is required and should be imported and used one time as a child of your root-level component**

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

### Putting it all together

Let's build a basic IoT application that will display a line chart and visualize the last 15 minutes of time series data for the property defined in the TwinMaker entity history query.

Using your React starter project:

**1. Install the IoT AppKit dependencies**

```shell
npm install -S \
  @iot-app-kit/react-components \
  @iot-app-kit/scene-composer \
  @iot-app-kit/source-iottwinmaker
```

**2. Create a CSS file**

```shell
touch src/styles.css
```

**3. Edit the the CSS file**

Open `src/styles.css`, paste the following CSS code, and save the file.

```css
/* Set the application container to the size of the browser viewport and center the content */
#app {
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  width: 100vw;
  height: 100vh;
}

/* Set a size on the chart container so that the IoT AppKit component sizes itself accordingly */
.chart {
  width: 90%;
  height: 40%;
}
```

**4. Edit the application entry-point file**

Open `src/index.tsx`, delete the existing code, paste the following React code, and save the file.

**NOTE: You must update the placeholder values with those specific to your AWS account and TwinMaker project.**

```tsx
import { createRoot } from 'react-dom/client';

// Import IoT AppKit dependencies
import { LineChart, WebglContext } from '@iot-app-kit/react-components';
import { initialize, type TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';

// Import IoT AppKit styles
import '@iot-app-kit/components/styles.css';

// Import application styles
import './styles.css';

// AWS credential settings
const AWS_CREDENTIALS_ACCESS_KEY_ID: string = 'ASIAXDNCK5OSVQPTL5G2';
const AWS_CREDENTIALS_SECRET_ACCESS_KEY: string = 'OhIcD+9CX131arPqkFtxdwEKM25WDIrqSp/LsV3A';
const AWS_CREDENTIALS_SESSION_TOKEN: string =
  "IQoJb3JpZ2luX2VjEM///////////wEaCXVzLWVhc3QtMSJHMEUCIQCWqMoSYunfUU/yYDA95cr8M6YQBz5x9NODCSl7o5QdpAIgXp4MnQjwhRFafT4XFPW3uafgHUZU8jWo2lFP5cdpwCAqnwIISBAAGgw0ODgzNTYxMTMzMTciDAE2vLoZlbN7qaIcbSr8AUHOtslPAyAYaYIGkot1o1zVLtvo2YoUPuloBRfD2LfHNcE+sIS+MZSvS/bI2Ye+ktvXDxane6/EpaUJnozZPpWkL6/4OL8sf136Q41TK0+8AarH0rWbzNorOEHjS8ILAEeRuIienWxWlSOGH8lKLnWIE1gKULH0uLfU2Jrt3QFi33ALwAYVUa/yP8lP34xz5r9cC30xI7NbFhflJOUhGDMYWLSRWZ5Ep5BwqRDiCCdUzjs/GJKto7UHv+lbZi7hK9p9GAPMhKmel/PBbSnY5L5jTb+VgsFdvwHESNXm3FyG+4OktjUZ0ZCdqktlSS6uCwm17gMbuOBl8aGnQzChnZulBjqdAZFGaZG/MTClxHt4FfODDC5i6Uv2zCffp8PVziSI8gShexuY/oyemeyKDx2enui3vuCK1MY3c4vHiElPl/6bwhAIZ6f8wPIk/FS0PC+YyKmxKH+j1Vp4K8+5uHYAdHqktJjoqgZi/vKAOjbSjEt1bVp0rXOkUJ0S1OxPhnMXpY4VelWfDTqeqiUomh9BLFu1IL7cKvC6G2hSI5KCvUU=";
const AWS_REGION: string = 'us-east-1';
const AWS_CREDENTIALS_EXPIRATION_IN_MS: number = 1688696673000;

// AWS IoT TwinMaker settings
const AWS_IOT_TWINMAKER_WORKSPACE_NAME: string = 'cookiefactory_demo_v2_0_2';
const AWS_IOT_TWINMAKER_COMPONENT_NAME: string = 'CookieLineComponent';
const AWS_IOT_TWINMAKER_ENTITY_ID: string = 'FREEZER_TUNNEL_e12e0733-f5df-4604-8f10-417f49e6d298';
const AWS_IOT_TWINMAKER_ENTITY_PROPERTY_NAME: string = 'Temperature';

// Initialize the TwinMaker data source
const { query } = initialize(AWS_IOT_TWINMAKER_WORKSPACE_NAME, {
  awsCredentials: {
    accessKeyId: AWS_CREDENTIALS_ACCESS_KEY_ID,
    expiration: new Date(AWS_CREDENTIALS_EXPIRATION_IN_MS),
    secretAccessKey: AWS_CREDENTIALS_SECRET_ACCESS_KEY,
    sessionToken: AWS_CREDENTIALS_SESSION_TOKEN,
  },
  awsRegion: AWS_REGION,
});

// Create a TwinMaker entity history query
const historyQuery: TwinMakerEntityHistoryQuery = {
  componentName: AWS_IOT_TWINMAKER_COMPONENT_NAME,
  entityId: AWS_IOT_TWINMAKER_ENTITY_ID,
  properties: [
    {
      propertyName: AWS_IOT_TWINMAKER_ENTITY_PROPERTY_NAME,
    },
  ],
};

// Create a time series query
const timeSeriesDataQuery = query.timeSeriesData(historyQuery);

const element = document.getElementById('app');

if (element) {
  createRoot(element).render(<App />);
}

function App() {
  return (
    <>
      <h2>My Line Chart Application</h2>
      <section className="chart">
        {/* Pass the time series query to the LineChart component
            and set the time window to 15 minutes from live */}
        <LineChart queries={[timeSeriesDataQuery]} viewport={{ duration: '15m' }} />
      </section>
      <WebglContext />
    </>
  );
}
```

**5. Start your development server**

```shell
npm run dev
```

**6. Test your application**

Navigate to [https://localhost:8080](https://localhost:8080). Your application will look similar to this view but with your property name and data.

![my-line-chart-app](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/2302741/599ce477-7044-40d0-977d-2fed889c623f)

<a id="section2"></a>

## Topic 2: IoT AppKit components

<a id="section3"></a>

## Topic 3: IoT AppKit React hooks
