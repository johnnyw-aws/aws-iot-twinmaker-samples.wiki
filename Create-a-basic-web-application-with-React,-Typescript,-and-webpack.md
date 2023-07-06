This tutorial explains how to create a basic React web application. To provide an enhanced development experience and tooling, the project is configured to use [Typescript](https://www.typescriptlang.org/) for type safety and [webpack](https://webpack.js.org/) for building and bundling the application code.

# Prerequisites

Before you begin, verify that your development environment has the minimum versions of Node.js and npm and an IDE or simple code editor installed.

1. [Node.js 16+](https://nodejs.org). **npm recommends using a Node version manager, e.g. [nvm](https://github.com/nvm-sh/nvm) to install Node.js and npm.**
1. [npm 8+](https://www.npmjs.com/). npm is automatically installed when you install Node.js or a Node.js version manager.
1. An IDE or code editor of your choice, e.g. [AWS Cloud9](https://console.aws.amazon.com/cloud9) or [Visual Studio Code](https://code.visualstudio.com/).

# Steps

### [Section 1: Establish a project and install its dependencies](#section1)

1. [Create the project directory](#step1)
1. [Initialize the project package](#step2)
1. [Install development dependencies](#step3)
1. [Install runtime dependencies](#step4)

### [Section 2: Create project files and content](#section2)

5. [Create a Typescript configuration file](#step-create-typescript-config)
1. [Edit the Typescript configuration file](#step6)
1. [Create a webpack configuration file](#step5)
1. [Edit the webpack configuration file](#step6)
1. [Edit the `package.json` file](#step7)
1. [Create a HTML template file](#step8)
1. [Edit the HTML template file](#step9)
1. [Create the application source directory](#step10)
1. [Create the application entry-point file](#step11)
1. [Edit the application entry-point file](#step12)

### [Section 3: Build and run the application](#section3)

13. [Start the development server](#step13)
1. [Test the application](#step14)

<a id="section1"></a>

## Section 1: Establish a project and install its dependencies

After completing this section, your project structure should be:

```diff
+ myapp
+ |- package-lock.json
+ |- packge.json
```

<a id="step1"></a>

### 1. Create the project directory

```shell
mkdir myapp && cd myapp
```

<a id="step2"></a>

### 2. Initialize the project package

For more information about npm or how to use it, visit the [npm documentation site](https://docs.npmjs.com).

```shell
npm init -y
```

<a id="step3"></a>

### 3. Install development dependencies

```shell
npm install -D \
  @babel/core @babel/preset-env @babel/preset-react @babel/preset-typescript \
  webpack webpack-cli webpack-dev-server \
  babel-loader css-loader style-loader \
  html-webpack-plugin mini-css-extract-plugin \
  sass sass-loader \
  typescript typescript-plugin-css-modules \
  path \
  @types/react-dom
```

<a id="step4"></a>

### 4. Install runtime dependencies

```shell
npm install -S react react-dom
```

<a id="section2"></a>

## Section 2: Create project files and content

After completing this section, your project structure should be:

```diff
  myapp
  |- package-lock.json
  |- packge.json
+ |- index.html
+ |- src/
+   |- index.tsx
+ |- webpack.config.js
```

<a id="step5"></a>

### 5. Create a webpack configuration file

```shell
touch webpack.config.js
```

<a id="step6"></a>

### 6. Edit the webpack configuration file

Open `webpack.config.js`, paste the following configuration code, and save.

For more information about webpack or how to use it, visit the [webpack documentation site](https://webpack.js.org/concepts/).

```js
import HtmlWebpackPlugin from 'html-webpack-plugin';
import MiniCssExtractPlugin from 'mini-css-extract-plugin';
import path from 'path';
import { fileURLToPath } from 'url';

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

export default {
  devServer: {
    https: true,
    hot: true,
    port: 8080,
    static: './public/',
  },

  devtool: 'inline-source-map',
  entry: './src/index.tsx',
  mode: 'development',

  module: {
    rules: [
      {
        test: /\.(ts|js)x?$/,
        use: {
          loader: 'babel-loader',
          options: {
            presets: [
              '@babel/preset-env',
              ['@babel/preset-react', { runtime: 'automatic' }],
              '@babel/preset-typescript',
            ],
          },
        },
        exclude: /node_modules/,
      },
      {
        test: /\.css$/i,
        use: [
          'style-loader',
          {
            loader: 'css-loader',
            options: { modules: { auto: true } },
          },
        ],
      },
      {
        test: /\.s[ac]ss$/i,
        use: ['style-loader', 'css-loader', 'sass-loader']
      }
    ],
  },

  output: {
    filename: '[name].js',
    path: path.resolve(__dirname, '/dev/'),
  },

  plugins: [
    new HtmlWebpackPlugin({ template: './index.html' }),
    new MiniCssExtractPlugin({ filename: '[name].css', chunkFilename: '[name].css' }),
  ],

  resolve: {
    extensions: ['.tsx', '.ts', '.js', '.css', '.scss'],
  },
};
```

<a id="step7"></a>

### 7. Edit the `package.json` file

Open `package.json`, add the following properties, and save.

```json
{
  ...
  "scripts": {
    ...
    "dev": "webpack serve --config webpack.config.js"
  }
  ...
  "type": "module"
}
```

At this point, your `package.json` should be similar to following (package version numbers may vary):

```json
{
  "name": "myapp",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "webpack serve --config webpack.config.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "devDependencies": {
    "@babel/core": "^7.22.6",
    "@babel/preset-env": "^7.22.6",
    "@babel/preset-react": "^7.22.5",
    "@babel/preset-typescript": "^7.22.5",
    "@types/react-dom": "^18.2.6",
    "babel-loader": "^9.1.2",
    "css-loader": "^6.8.1",
    "html-webpack-plugin": "^5.5.3",
    "mini-css-extract-plugin": "^2.7.6",
    "path": "^0.12.7",
    "style-loader": "^3.3.3",
    "typescript": "^5.1.6",
    "typescript-plugin-css-modules": "^5.0.1",
    "webpack": "^5.88.1",
    "webpack-cli": "^5.1.4",
    "webpack-dev-server": "^4.15.1"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "type": "module"
}
```

<a id="step8"></a>

### 8. Create a HTML template file

```shell
touch index.html
```

<a id="step9"></a>

### 9. Edit the HTML template file

Open `index.html`, paste the following HTML code, and save.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My Application</title>
  </head>
  <body>
    <main id="app"></main>
  </body>
</html>
```

<a id="step10"></a>

### 10. Create the application source directory

```shell
mkdir src
```

<a id="step11"></a>

### 11. Create an application entry-point file

```shell
touch src/index.tsx
```

<a id="step12"></a>

### 12. Edit the application entry-point file

Open `index.tsx`, paste the following React code, and save.

```tsx
import { createRoot } from 'react-dom/client';

const element = document.getElementById('app');

if (element) {
  createRoot(element).render('Hello world!');
}
```

<a id="section3"></a>

## Section 3: Build and run the application

<a id="step13"></a>

### 13. Start the development server

The development server will start and run the application on port `8080`.

```shell
npm run dev
```

<a id="step14"></a>

### 14. Test the application

Navigate to [https://localhost:8080](https://localhost:8080). Your browser should display "Hello world!"

![hello-world-view](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/2302741/565e3135-1e03-4915-a47a-1728837cd6e4)

**NOTE: The development server creates a self-signed SSL certificate. If your browser warns you of this, accept the "Potential Security Risk Ahead" warning and proceed to the application.**

![browser-warning](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/2302741/f9a0aa71-e401-4879-882f-b38bcebd606b)

