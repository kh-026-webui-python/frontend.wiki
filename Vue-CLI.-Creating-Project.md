## Why a CLI?
CLI stands for Command Line Interface, and the Vue CLI provides a full system for rapid Vue.js development. This means it does a lot of tedious work for us and provides us with valuable features out-of-the-box.

* It allows us to select which libraries our project will be using Then it automatically plugs them into the project.

* It Configures Webpack When we build our app with Webpack, all of our JavaScript files, our CSS, and our dependencies get properly bundled together, minified and optimized.

* It allows us to write our HTML, CSS & JavaScript however we like We can use single-file .vue components, TypeScript, SCSS, Pug, the latest versions of ECMAScript, etc.

* It enables Hot Module Replacement (HMR) So when you save your project, changes appear instantly in the browser. This configuration is based on webpack-dev-server.

## Installing the CLI
In order to use the CLI, you’ll need to have Node.js version 8 or above installed (8.10.0+ is recommended) and [npm](https://github.com/kh-026-webui-python/frontend/wiki/NPM)  
To install the CLI, run this command in your terminal:

    npm i -g @vue/cli
## Creating a Vue project
There are two ways we can create our project. With the newer Vue UI, or directly from the command line, which we’ll do now with:

    vue create project-name
This command will start the creation of a Vue project, with the name of "project-name".

We’ll then be prompted with the option to pick a default preset or to manually select features. Using the down arrow key, we’ll highlight Manually select features, then hit enter.
## Serving our Project
Once our project is done being created, we can 
`cd project-name`  

 In order to view it live in our browser, we’ll run this command: 
`npm run serve`  

![Home page ](https://d2mxuefqeaa7sj.cloudfront.net/s_4F0B8E7AB4E6ED4B9E26FFEEF7D345C2DAFD5E5BAADEA28ACC924E6DE74CDBBD_1531780224564_7.png)