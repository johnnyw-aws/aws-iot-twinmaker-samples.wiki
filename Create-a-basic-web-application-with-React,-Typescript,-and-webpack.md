This tutorial explains how to create a basic React web application. To provide an enhanced development experience and tooling, the project is configured to use [TypeScript](https://www.typescriptlang.org/) for type safety and [webpack](https://webpack.js.org/) for building and bundling the application code.

**Note:** This tutorial requires that you use one of the following operating systems: cloud9, OS and Linux.

# Prerequisites

Before you begin, verify that you have the following prerequisites:

1. You have downloaded [Node.js 16+](https://nodejs.org). **npm recommends using a Node version manager, e.g. [nvm](https://github.com/nvm-sh/nvm) to install Node.js and npm.**
1. [npm 8+](https://www.npmjs.com/) is installed on your machine. npm is automatically installed when you install Node.js or a Node.js version manager.
1. An IDE or code editor of your choice, for example [AWS Cloud9](https://console.aws.amazon.com/cloud9) or [Visual Studio Code](https://code.visualstudio.com/).

# Steps

**[Section 1: Establish a project and its install dependencies](#section-1-establish-a-project-and-install-its-dependencies)**

- [Create the project directory](#create-the-project-directory)
- [Initialize the project package](#initialize-the-project-package)
- [Install the development dependencies](#install-the-development-dependencies)
- [Install the runtime dependencies](#install-the-runtime-dependencies)

**[Section 2: Create project files and content](#section-2-create-project-files-and-content)**

- [Create the TypeScript configuration file](#create-the-typescript-configuration-file)
- [Create the webpack configuration file](#create-the-webpack-configuration-file)
- [Edit the package file](#edit-the-package-file)
- [Create the HTML template file](#create-the-html-template-file)
- [Create the application source directory](#create-the-application-source-directory)
- [Create the application entry-point file](#create-the-application-entry-point-file)

**[Section 3: Build and run the application](#section-3-build-and-run-the-application)**

- [Start the development server](#start-the-development-server)
- [Test the application](#test-the-application)

## Section 1: Establish a project and install its dependencies

This topic will show you how to setup the required project files and install the dependencies.

### Create the project directory

```shell
mkdir myapp && cd myapp
```

### Initialize the project package

For more information about npm or how to use it, visit the [npm documentation site](https://docs.npmjs.com).

```shell
npm init -y
```

### Install the development dependencies

```shell
npm install -D \
  @babel/core @babel/preset-env @babel/preset-react @babel/preset-typescript \
  webpack webpack-cli webpack-dev-server \
  babel-loader css-loader style-loader \
  html-webpack-plugin mini-css-extract-plugin \
  sass sass-loader \
  typescript \
  path \
  @types/react-dom
```

### Install the runtime dependencies

```shell
npm install -S react react-dom
```

After completing this section, your project structure should be:

```diff
+ myapp
+ |- node_modules/
+ |- package-lock.json
+ |- packge.json
```
## Section 2: Create project files and content

After completing this section, your project structure should be:

```diff
  myapp
  |- node_modules/
+ |- src/
+   |- index.tsx
+ |- index.html
  |- package-lock.json
  |- packge.json
+ |- tsconfig.json
+ |- webpack.config.js
```

### Create the TypeScript configuration file

Create the file.

```shell
touch tsconfig.json
```

Open `tsconfig.json`, paste the following configuration code, and save.

For more information about TypeScript, its configuration, or how to use it, visit the [TypeScript documentation site](https://www.typescriptlang.org/docs/).

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "useDefineForClassFields": true,
    "lib": ["DOM", "DOM.Iterable", "ESNext"],
    "allowJs": false,
    "skipLibCheck": true,
    "esModuleInterop": false,
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "forceConsistentCasingInFileNames": true,
    "verbatimModuleSyntax": true,
    "module": "ESNext",
    "moduleResolution": "Node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": false,
    "jsx": "react-jsx",
    "baseUrl": ".",
    "outDir": "./dist/"
  },
  "include": ["src"],
  "exclude": ["node_modules"]
}
```

### Create the webpack configuration file

Create the file.

```shell
touch webpack.config.js
```

Open `webpack.config.js`, paste the following configuration code, and save.

For more information about webpack, its configuration, or how to use it, visit the [webpack documentation site](https://webpack.js.org/concepts/).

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
        use: ['style-loader', 'css-loader'],
      },
      {
        test: /\.s[ac]ss$/i,
        use: ['style-loader', 'css-loader', 'sass-loader'],
      },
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

### Edit the package file

Open `package.json`, add the following properties, and save.

```shell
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

At this point, your `package.json` should be similar to following example (package versions may vary).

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
    "@babel/core": "^7.22.8",
    "@babel/preset-env": "^7.22.7",
    "@babel/preset-react": "^7.22.5",
    "@babel/preset-typescript": "^7.22.5",
    "@types/react-dom": "^18.2.6",
    "babel-loader": "^9.1.2",
    "css-loader": "^6.8.1",
    "html-webpack-plugin": "^5.5.3",
    "mini-css-extract-plugin": "^2.7.6",
    "path": "^0.12.7",
    "sass": "^1.63.6",
    "sass-loader": "^13.3.2",
    "style-loader": "^3.3.3",
    "typescript": "^5.1.6",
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

### Create the HTML template file

Create the file.

```shell
touch index.html
```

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

### Create the application source directory

```shell
mkdir src
```

### Create the application entry-point file

Create the file.

```shell
touch src/index.tsx
```

Open `index.tsx`, paste the following React code, and save.

```tsx
import { createRoot } from 'react-dom/client';

const element = document.getElementById('app');

if (element) {
  createRoot(element).render('Hello world!');
}
```

## Section 3: Build and run the application

### Start the development server

The development server is configured to run the application on port `8080`.

For more information about the development server and its configuration options, visit the [webpack documentation site](https://webpack.js.org/configuration/dev-server/#devserver).

```shell
npm run dev
```

### Test the application

Navigate to [https://localhost:8080](https://localhost:8080). Your browser should display "Hello world!" <sup>[(See note)](#test-note)</sup>

![hello-world-view](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/2302741/565e3135-1e03-4915-a47a-1728837cd6e4)

<a id="test-note"></a>
**NOTE: The development server creates a self-signed SSL certificate. If your browser warns you of this, accept the "Potential Security Risk Ahead" warning and proceed to the application.**

![browser-warning](https://github.com/johnnyw-aws/aws-iot-twinmaker-samples/assets/2302741/f9a0aa71-e401-4879-882f-b38bcebd606b)
