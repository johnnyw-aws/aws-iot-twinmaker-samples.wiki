This tutorial explains how to build an IoT dashboard application in [React](https://react.dev/) using [AWS IoT TwinMaker](https://console.aws.amazon.com/iottwinmaker) (TwinMaker) and [IoT Application Kit](https://awslabs.github.io/iot-app-kit/) (IoT AppKit).

TwinMaker is an AWS IoT service that you can use to build operational digital twins of physical and digital systems.

IoT AppKit is an open-source library that offers a variety of React components and a TwinMaker data source specifically developed to enable your IoT and digital twin applications.

# Prerequisites

To work with TwinMaker in this tutorial, you will need:

1. An AWS Account and the necessary permissions to use TwinMaker. If you already have TwinMaker set up, you can proceed to the next section. Otherwise, follow the [instructions] to set up an account and configure authentication. The instructions will guide you through the necessary steps to ensure successful completion.

1. A TwinMaker workspace. If you already have an AWS IoT TwinMaker workspace set up, you can proceed to the next section. Otherwise, follow the [instructions] to create one.

1. **Cookie Factory v2 demo deployed to your AWS account. Resources created for the demo will be used in this tutorial.**

1. Minimum versions of Node.js, npm, and an IDE or simple code editor installed.

   - [Node.js 16+](https://nodejs.org). **npm recommends using a Node version manager, e.g. [nvm](https://github.com/nvm-sh/nvm) to install Node.js and npm.**

   - [npm 8+](https://www.npmjs.com/). npm is automatically installed when you install Node.js or a Node.js version manager.

   - An IDE or code editor of your choice, e.g. [AWS Cloud9](https://console.aws.amazon.com/cloud9) or [Visual Studio Code](https://code.visualstudio.com/).

1. A React starter project. To ensure your project is properly configured for this tutorial, complete the [Create a basic web application with React, Typescript, and webpack](./create-a-basic-web-application-with-React,-Typescript,-and-webpack) tutorial to create a basic React project with the required dependencies and configuration.

1. Experience building a React application with IoT AppKit. If you would like learn how to build applications with React and IoT AppKit, complete the [How to use IoT Application Kit in a React web application](./how-to-use-iot-application-kit-in-a-react-web-application) tutorial.

# Build a basic IoT dashboard

- [Install IoT AppKit packages](#install-iot-appkit-packages)
- [Import React and IoT AppKit modules](#import-react-and-iot-appkit-modules)
- [Set your AWS credentials](#set-your-aws-credentials)
- [Set your TwinMaker workspace name](#set-your-twinmaker-workspace-name)
- [Set the time span for the dashboard](#set-the-time-span-for-the-dashboard)
- [Create styles for the alarm visualization](#create-styles-for-the-alarm-visualization)
- [Create styles for the data visualizations](#create-styles-for-the-data-visualizations)
- [Initialize the TwinMaker data source](#initialize-the-twinmaker-data-source)
- [Create the TwinMaker queries](#create-the-twinmaker-queries)
- [Put it all together](#put-it-all-together)

## Install IoT AppKit packages

IoT AppKit is a [collection of npm packages](https://www.npmjs.com/search?q=iot-app-kit) you install individually as needed based on your application requirements. For the dashboard application, the following packages are required.

```shell
npm install -S @iot-app-kit/react-components @iot-app-kit/source-iottwinmaker
```

## Import React and IoT AppKit modules

```tsx
import { createRoot } from 'react-dom/client';
import type { DurationViewport, StyleSettingsMap, Threshold } from '@iot-app-kit/core';
import { LineChart, StatusTimeline, TimeSync, WebglContext } from '@iot-app-kit/react-components';
import { initialize, type TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';
```

## Set your AWS credentials

The dashboard application will access resources under your AWS account. Update the `__FILL_IN__` placeholder values with those specific to your AWS account credentials.

```tsx
const AWS_CREDENTIALS_ACCESS_KEY_ID: string = '__FILL_IN__';
const AWS_CREDENTIALS_SECRET_ACCESS_KEY: string = '__FILL_IN__';
const AWS_CREDENTIALS_SESSION_TOKEN: string = '__FILL_IN__';
const AWS_CREDENTIALS_EXPIRATION_IN_MS: number = __FILL_IN__;
const AWS_REGION: string = '__FILL_IN__';
```
## Set your TwinMaker workspace name

The dashboard application will use resources created for the Cookie Factory v2 demo. Update the `__FILL_IN__` placeholder value with the name of the TwinMaker workspace you created when deploying the demo.

```tsx
const AWS_IOT_TWINMAKER_WORKSPACE_NAME: string = '__FILL_IN__';
```

## Set the time span for the dashboard

The dashboard application queries historical data for a specified time range from live (now). Set the time span to 15 minutes.

```tsx
const VIEWPORT_TIME_SPAN_IN_MIN = 15;
```

IoT AppKit components accept a `DurationViewport` for setting a time span, but in milliseconds. Convert `VIEWPORT_TIME_SPAN_IN_MIN` to milliseconds and set the viewport `duration` property.

To learn more about the IoT AppKit viewport and how to use it, visit the [IoT AppKit documentation](https://awslabs.github.io/iot-app-kit/?path=/docs/core-viewport--docs).

```tsx
const VIEWPORT: DurationViewport = { duration: VIEWPORT_TIME_SPAN_IN_MIN * 60 * 1000 };
```

## Create styles for the alarm visualization

The IoT AppKit `Threshold` allows you to optionally style the `StatusTimeline` visualization based on a property's latest value. For the dashboard application, if the `AlarmMessage` property value is "High," it will color the data block red. If the value is "Medium," it will color the data block dark orange. And so forth as shown below.

To learn more about IoT AppKit thresholds and how to use them, visit the [IoT AppKit documentation](https://awslabs.github.io/iot-app-kit/?path=/docs/core-thresholds--docs).

```tsx
const THRESHOLDS: Threshold<'High' | 'Medium' | 'Low' | 'Normal'>[] = [
  {
    color: 'red',
    value: 'High',
    comparisonOperator: 'EQ',
  },
  {
    color: 'darkorange',
    value: 'Medium',
    comparisonOperator: 'EQ',
  },
  {
    color: 'gold',
    value: 'Low',
    comparisonOperator: 'EQ',
  },
  {
    color: 'darkgreen',
    value: 'Normal',
    comparisonOperator: 'EQ',
  },
];
```

## Create styles for the data visualizations

The IoT AppKit `StyleSettingsMap` allows you to optionally style visualization components. For the dashboard application, the `Temperature` property line chart plot will be teal, and the `Speed` property line chart plot will be purple.

To learn more about styling IoT AppKit components and how to use `StyleSettingsMap`, visit the [IoT AppKit documentation](https://awslabs.github.io/iot-app-kit/?path=/docs/core-styles--docs).

```tsx
const LINE_CHART_STYLES: StyleSettingsMap = {
  ['Temperature']: { color: 'teal' },
  ['Speed']: { color: 'purple' },
};
```

## Initialize the TwinMaker data source

To query data from TwinMaker, first initialize the IoT AppKit TwinMaker data source.

To learn more about the TwinMaker data source and how to use it, visit the [IoT AppKit documentation](https://awslabs.github.io/iot-app-kit/?path=/docs/data-sources-aws-iot-twinmaker--docs).

```tsx
const { query } = initialize(AWS_IOT_TWINMAKER_WORKSPACE_NAME, {
  awsCredentials: {
    accessKeyId: AWS_CREDENTIALS_ACCESS_KEY_ID,
    expiration: new Date(AWS_CREDENTIALS_EXPIRATION_IN_MS),
    secretAccessKey: AWS_CREDENTIALS_SECRET_ACCESS_KEY,
    sessionToken: AWS_CREDENTIALS_SESSION_TOKEN,
  },
  awsRegion: AWS_REGION,
});
```

## Create the TwinMaker queries

To query data from TwinMaker using IoT AppKit, create TwinMaker entity history queries (`TwinMakerEntityHistoryQuery`) for the entities and properties of interest. From those history queries, generate the time series queries (`TimeSeriesDataQuery`) that the IoT AppKit components will actually use to fetch data.

For the dashboard application, create the entity history query for the Freezer Tunnel properties `AlarmMessage`, `Temperature`, and `Speed` as defined on the `CookieLineComponent` component.

```tsx
const historyQuery: TwinMakerEntityHistoryQuery = {
  componentName: 'CookieLineComponent',
  entityId: 'FREEZER_TUNNEL_e12e0733-f5df-4604-8f10-417f49e6d298',
  properties: [
    {
      propertyName: 'AlarmMessage',
      refId: 'AlarmMessage',
    },
    {
      propertyName: 'Temperature',
      refId: 'Temperature',
    },
    {
      propertyName: 'Speed',
      refId: 'Speed',
    },
  ],
};
```

Next, generate the time series query for the alarm property `AlarmMessage`. Pass a history query for just the alarm property to the `query` module's `timeSeriesData`.

```tsx
const alarmTimeSeriesQuery = query.timeSeriesData({
  componentName: historyQuery.componentName,
  entityId: historyQuery.entityId,
  properties: [historyQuery.properties[0]],
});
```

Finally, generate the time series queries for the data properties `Temperature` and `Speed`. So you can visualize each property on its own chart, map over the `properties` of the history query, filtering out the alarm property, and generate a time series query for each.

```tsx
const dataTimeSeriesQueries = historyQuery.properties
  .filter((property) => property.propertyName !== 'AlarmMessage')
  .map((property) => {
    return query.timeSeriesData({
      componentName: historyQuery.componentName,
      entityId: historyQuery.entityId,
      properties: [property],
    });
  });
```

## Put it all together

Let's build a basic IoT application that will display a line chart and visualize the last 15 minutes of time series data for the property defined in the TwinMaker entity history query.

Using your React starter project:

**1. Install the IoT AppKit dependencies**

```shell
npm install -S @iot-app-kit/react-components @iot-app-kit/source-iottwinmaker
```

**2. Create a CSS file**

Create the file.

```shell
touch src/styles.css
```

Open `src/styles.css`, paste the following CSS code, and save the file.

```css
* {
  box-sizing: border-box;
}

/* Element selectors */

body {
  display: flex;
  min-height: 100vh;
  padding: 15px 30px 30px;
  background-color: #e6e6e7;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans',
    'Helvetica Neue', sans-serif;
  color: #445;
}

h1 {
  margin: 0;
  font-weight: 300;
}

h2 {
  margin: 0;
  font-weight: 400;
}

h3 {
  margin: 0;
  font-weight: 500;
}

/* Id selectors */

#app {
  flex: 1;
  display: flex;
  flex-direction: column;
  row-gap: 15px;
}

/* Class selectors */

.card {
  display: flex;
  flex-direction: column;
  padding: 17px 30px 30px;
  background-color: white;
  border-radius: 10px;
  box-shadow: 0 0 10px rgb(0, 0, 0, 0.2);
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
}

.charts {
  display: flex;
  flex-direction: column;
  width: 100%;
  margin-top: 15px;
  padding-top: 15px;
  border-top: solid 1px #e6e6e6;
}

/* Set a size on the chart container so that the IoT AppKit component sizes itself accordingly */
.charts .chart {
  width: 100%;
  height: 260px;
}

.charts .alarm {
  height: 200px;
}
```

**3. Edit the application entry-point file**

Open `src/index.tsx`, delete the existing code, paste the following React code, and save the file.

**NOTE: You must update the `__FILL_IN__` placeholder values with those specific to your AWS account credentials and TwinMaker project.**

```tsx
import { createRoot } from 'react-dom/client';
import type { DurationViewport, StyleSettingsMap, Threshold } from '@iot-app-kit/core';
import { LineChart, StatusTimeline, TimeSync, WebglContext } from '@iot-app-kit/react-components';
import { initialize, type TwinMakerEntityHistoryQuery } from '@iot-app-kit/source-iottwinmaker';

import '@iot-app-kit/components/styles.css';
import './styles.css';

// AWS account settings
const AWS_CREDENTIALS_ACCESS_KEY_ID: string = '__FILL_IN__';
const AWS_CREDENTIALS_SECRET_ACCESS_KEY: string = '__FILL_IN__';
const AWS_CREDENTIALS_SESSION_TOKEN: string = '__FILL_IN__';
const AWS_CREDENTIALS_EXPIRATION_IN_MS: number = __FILL_IN__;
const AWS_REGION: string = '__FILL_IN__';

// AWS IoT TwinMaker settings
const AWS_IOT_TWINMAKER_WORKSPACE_NAME: string = '__FILL_IN__';

const VIEWPORT_TIME_SPAN_IN_MIN = 15;
const VIEWPORT: DurationViewport = { duration: VIEWPORT_TIME_SPAN_IN_MIN * 60 * 1000 };

const THRESHOLDS: Threshold<'High' | 'Medium' | 'Low' | 'Normal'>[] = [
  {
    color: 'red',
    value: 'High',
    comparisonOperator: 'EQ',
  },
  {
    color: 'darkorange',
    value: 'Medium',
    comparisonOperator: 'EQ',
  },
  {
    color: 'gold',
    value: 'Low',
    comparisonOperator: 'EQ',
  },
  {
    color: 'darkgreen',
    value: 'Normal',
    comparisonOperator: 'EQ',
  },
];

const LINE_CHART_STYLES: StyleSettingsMap = {
  ['Temperature']: { color: 'teal' },
  ['Speed']: { color: 'purple' },
};

const { query } = initialize(AWS_IOT_TWINMAKER_WORKSPACE_NAME, {
  awsCredentials: {
    accessKeyId: AWS_CREDENTIALS_ACCESS_KEY_ID,
    expiration: new Date(AWS_CREDENTIALS_EXPIRATION_IN_MS),
    secretAccessKey: AWS_CREDENTIALS_SECRET_ACCESS_KEY,
    sessionToken: AWS_CREDENTIALS_SESSION_TOKEN,
  },
  awsRegion: AWS_REGION,
});

const historyQuery: TwinMakerEntityHistoryQuery = {
  componentName: 'CookieLineComponent',
  entityId: 'FREEZER_TUNNEL_e12e0733-f5df-4604-8f10-417f49e6d298',
  properties: [
    {
      propertyName: 'AlarmMessage',
      refId: 'AlarmMessage',
    },
    {
      propertyName: 'Temperature',
      refId: 'Temperature',
    },
    {
      propertyName: 'Speed',
      refId: 'Speed',
    },
  ],
};

const alarmTimeSeriesQuery = query.timeSeriesData({
  componentName: historyQuery.componentName,
  entityId: historyQuery.entityId,
  properties: [historyQuery.properties[0]],
});

const dataTimeSeriesQueries = historyQuery.properties
  .filter((property) => property.propertyName !== 'AlarmMessage')
  .map((property) => {
    return query.timeSeriesData({
      componentName: historyQuery.componentName,
      entityId: historyQuery.entityId,
      properties: [property],
    });
  });

const element = document.getElementById('app');

if (element) {
  createRoot(element).render(<App />);
}

function App() {
  // Iterate over the `dataTimeSeriesQueries` and create a LineChart for each
  const lineCharts = dataTimeSeriesQueries.map((query) => {
    return (
      // Make sure to set a unique key for each element, in this case the unique query string
      <div className="chart" key={query.toQueryString()}>
        <LineChart queries={[query]} viewport={VIEWPORT} styles={LINE_CHART_STYLES} />
      </div>
    );
  });

  return (
    <>
      <h2>Cookie Factory Monitor</h2>
      <section className="card">
        <section className="header">
          <h1>Freezer Tunnel Dashboard</h1>
          <span>Last {VIEWPORT_TIME_SPAN_IN_MIN} minutes</span>
        </section>
        <section className="charts">
          <TimeSync initialViewport={VIEWPORT}>
            <h3>Alarm status</h3>
            <div className="chart alarm">
              <StatusTimeline queries={[alarmTimeSeriesQuery]} thresholds={THRESHOLDS} />
            </div>
            <h3>Property data</h3>
            {lineCharts}
          </TimeSync>
        </section>
      </section>
      <WebglContext />
    </>
  );
}
```

**4. Start your development server**

```shell
npm run dev
```

**5. Test your application**

Navigate to [https://localhost:8080](https://localhost:8080). Your application should look similar to this view.

![iot-dashboard](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/2302741/d7676278-3174-48e7-9928-e020db80741e)
