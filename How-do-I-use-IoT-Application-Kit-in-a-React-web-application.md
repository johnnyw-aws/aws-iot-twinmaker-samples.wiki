This tutorial explains how to use [IoT Application Kit](https://awslabs.github.io/iot-app-kit/) (IoT AppKit) in a [React](https://react.dev/) web application.

[AWS IoT TwinMaker](https://console.aws.amazon.com/iottwinmaker) (TwinMaker) is an AWS IoT service that you can use to build operational digital twins of physical and digital systems.

IoT AppKit is an open-source library that offers a variety of React components and a TwinMaker data source specifically developed to enable your IoT and digital twin applications.

# Prerequisites

To work with AWS IoT TwinMaker in this tutorial, you will need:


1. An AWS Account and the necessary permissions to use AWS IoT TwinMaker. If you already have an AWS IoT TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions](../Create-your-AWS-account) to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.
1. An AWS IoT TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions](./How-to-create-my-workspace-in-TwinMaker%3F) to create one.

1. **The Cookie Factory v2 demo deployed to your AWS account. Resources created for the demo will be used in this tutorial.**

1. Minimum versions of Node.js, npm, and an IDE or simple code editor installed.

   - [Node.js 16+](https://nodejs.org). **npm recommends using a Node version manager, e.g. [nvm](https://github.com/nvm-sh/nvm) to install Node.js and npm.**

   - [npm 8+](https://www.npmjs.com/). npm is automatically installed when you install Node.js or a Node.js version manager.

   - An IDE or code editor of your choice, e.g. [AWS Cloud9](https://console.aws.amazon.com/cloud9) or [Visual Studio Code](https://code.visualstudio.com/).

1. A React starter project. To ensure your project is properly configured for this tutorial, complete the [Create a basic web application with React, Typescript, and webpack](./create-a-basic-web-application-with-React,-Typescript,-and-webpack) tutorial to create a basic React project with the required dependencies and configuration.

# Goal

Learn how to use IoT AppKit to build IoT-enabled React web applications.

# Build a basic IoT AppKit application

You will learn about implementing IoT AppKit and using it to build a web application that will visualize Cookie Factory Freezer Tunnel temperature data.

- [Installing IoT AppKit packages](#installing-iot-appkit-packages)
- [Importing IoT AppKit modules](#importing-iot-appkit-modules)
- [Importing IoT AppKit styles](#importing-iot-appkit-styles)
- [Setting your AWS credentials](#setting-your-aws-credentials)
- [Setting your AWS IoT TwinMaker workspace name](#setting-your-AWS-IoT-twinmaker-workspace-name)
- [Creating an AWS IoT TwinMaker history query](#creating-an-AWS-IoT-twinmaker-history-query)
- [Creating a time series query](#creating-a-time-series-query)
- [Understanding `WebglContext`](#understanding-webglcontext)
- [Putting it all together](#putting-it-all-together)

## Installing IoT AppKit packages

IoT AppKit is a [collection of npm packages](https://www.npmjs.com/search?q=iot-app-kit) you install individually as needed based on your application requirements.

```shell
npm install -S @iot-app-kit/react-components @iot-app-kit/source-iottwinmaker
```

## Importing IoT AppKit modules

```tsx
import { LineChart, WebglContext } from '@iot-app-kit/react-components';
import { initialize, type TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';
```

## Importing IoT AppKit styles

So your charts look and behave as expected, you should import the IoT AppKit styles in one of your application components.

```tsx
import '@iot-app-kit/components/styles.css';
```

## Setting your AWS credentials

The application will access resources in your AWS account. Update the `__FILL_IN__` placeholder values specific to your AWS account credentials.

```tsx
const AWS_CREDENTIALS_ACCESS_KEY_ID: string = '__FILL_IN__';
const AWS_CREDENTIALS_SECRET_ACCESS_KEY: string = '__FILL_IN__';
const AWS_CREDENTIALS_SESSION_TOKEN: string = '__FILL_IN__';
const AWS_CREDENTIALS_EXPIRATION_IN_MS: number = __FILL_IN__;
const AWS_REGION: string = '__FILL_IN__';
```

## Setting your AWS IoT TwinMaker workspace name

The application will use resources created for the Cookie Factory v2 demo. Update the `__FILL_IN__` placeholder value with the name of the AWS IoT TwinMaker workspace you created when deploying the demo.

```tsx
const AWS_IOT_TWINMAKER_WORKSPACE_NAME: string = '__FILL_IN__';
```

## Creating an AWS IoT TwinMaker history query

To query data from AWS IoT TwinMaker using IoT AppKit, you create AWS IoT TwinMaker entity history queries (`TwinMakerEntityHistoryQuery`) for the entities and properties of interest. 

For the application, create the entity history query for the Freezer Tunnel property `Temperature` as defined on the `CookieLineComponent` component.

```tsx
import type { TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';

const historyQuery: TwinMakerEntityHistoryQuery = {
  componentName: 'CookieLineComponent',
  entityId: 'FREEZER_TUNNEL_e12e0733-f5df-4604-8f10-417f49e6d298',
  properties: [
    {
      propertyName: 'Temperature',
    },
  ],
};
```

## Creating a time series query

You create a time series query by passing a AWS IoT TwinMaker entity history query to the `query` module's `timeSeriesData` method. A time series query (`TimeSeriesDataQuery`) is the type of query IoT AppKit components actually use to fetch data.

```tsx
import { initialize } from '@iot-app-kit/source-iottwinmaker';

const { query } = initialize('__YOUR_TWINMAKER_WORKSPACE_NAME__', { ... });

const timeSeriesQuery = query.timeSeriesData(historyQuery);
```

## Understanding `WebglContext`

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

## Putting it all together

Let's build the application! Using your [React starter project](./create-a-basic-web-application-with-React,-Typescript,-and-webpack):

### 1. Install the IoT AppKit dependencies

```shell
npm install -S @iot-app-kit/react-components @iot-app-kit/source-iottwinmaker
```

### 2. Create a CSS file

Create the file.

```shell
touch src/styles.css
```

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

### 3. Edit the application entry-point file

Open `src/index.tsx`, delete the existing code, paste the following React code, and save the file.

**NOTE: You must update the `__FILL_IN__` placeholder values with your AWS account credentials and AWS IoT TwinMaker workspace name.**

```tsx
import { createRoot } from 'react-dom/client';

// Import IoT AppKit modules and types
import { LineChart, WebglContext } from '@iot-app-kit/react-components';
import { initialize, type TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';

// Import IoT AppKit styles
import '@iot-app-kit/components/styles.css';

// Import application styles
import './styles.css';

// Your AWS account credentials
const AWS_CREDENTIALS_ACCESS_KEY_ID: string = '__FILL_IN__';
const AWS_CREDENTIALS_SECRET_ACCESS_KEY: string = '__FILL_IN__';
const AWS_CREDENTIALS_SESSION_TOKEN: string = '__FILL_IN__';
const AWS_CREDENTIALS_EXPIRATION_IN_MS: number = __FILL_IN__;
const AWS_REGION: string = '__FILL_IN__';

// Your AWS IoT TwinMaker workspace name
const AWS_IOT_TWINMAKER_WORKSPACE_NAME: string = '__FILL_IN__';

// Initialize the AWS IoT TwinMaker data source
const { query } = initialize(AWS_IOT_TWINMAKER_WORKSPACE_NAME, {
  awsCredentials: {
    accessKeyId: AWS_CREDENTIALS_ACCESS_KEY_ID,
    expiration: new Date(AWS_CREDENTIALS_EXPIRATION_IN_MS),
    secretAccessKey: AWS_CREDENTIALS_SECRET_ACCESS_KEY,
    sessionToken: AWS_CREDENTIALS_SESSION_TOKEN,
  },
  awsRegion: AWS_REGION,
});

// Create the AWS IoT TwinMaker entity history query
const historyQuery: TwinMakerEntityHistoryQuery = {
  componentName: 'CookieLineComponent',
  entityId: 'FREEZER_TUNNEL_e12e0733-f5df-4604-8f10-417f49e6d298',
  properties: [
    {
      propertyName: 'Temperature',
    },
  ],
};

// Create the time series query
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

### 4. Start your development server

```shell
npm run dev
```

### 5. Test your application

Navigate to [https://localhost:8080](https://localhost:8080). Your application will look similar to this view but with your property data.

![my-line-chart-app](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/2302741/599ce477-7044-40d0-977d-2fed889c623f)
