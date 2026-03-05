> [Learning](../README.md)>[Learning Paths](./README.md)>My first Vue.js frontend

# ![logo](../logo/vuejsLogo.png)  My first Vue.js front-end

This tutorial is a simple introduction to front-end development with Vue.js.

## Prerequisites

1. [Node.js installed and configured in your development environment.]{https://mackcloud.mackenzie.br/gitlab/fci/learning/-/tree/0259cac856dedfaf5f8b113a567b8ca1aa939124/javascript}
2. Integrated development environment configured on your computer.

## Technologies used 

| Software/Hardware           | Operating System         |
| --------------------------- | ------------------------ |
| Node.js 16.0 or higher      | Windows, macOS, Linux    |
| Command Line                | Windows, macOS, Linux    |
| JS ECMAScript 11            | Windows, macOS, Linux    |
| Vue.js 3                    | Windows, macOS, Linux    |
| Visual Studio Code          |                          |
| Docker                      | macOS, Linux             |

## Vue.js

Created by Evan You, Vue.js is an open-source JavaScript framework for front-end web development. Currently in its third major version, if supports TypeScript, is easy to learn when comparing to other frameworks, offers a good perfomance and has a modular structure enables efficient organization in large projects.

By using Vue.js, the front-end development is accelerated, as it allows developers to work with minimal impact on the back-end archteture and existing workflows.

## Single Page Applications 

A Single Page Application (SPA) is a type of web application that loads a single web document containing all the HTML, JavaScript and CSS code. The content of this document is dinamically updated by a JavaScript APIs.

In an SPA, a web page is never fully refreshed. The core HTML, JavaScript and CSS are loaded only once by the browser, while additional resources are loaded dinamically and injected as needed, usually in response to user interation.

### My first SPA using Vue.js 

Understading SPAs helps clarify the core concepts behind modern JavaScripts frameworks, such as Vue.js, React.js and Angular.js.

1. Create a file named "index.html" with the following content: 

```html
<!DOCTYPE html> 
<html> 
<head> 
   <title>My first SPA with Vue.js using CDN</title> 
   <script src=https://unpkg.com/vue@3></script> 
</head> 
<body> 
   <div id="vue-app"> 
      <h1>{{text}}</h1> 
   </div> 
   <script> 
      const vm=Vue.createApp({ 
         data() { 
            return { 
               text:'Welcome to the Vue.js workshop!' 
            } 
         } 
  }) 
      vm.mount('#vue-app') 
   </script> 
   <style>	 
      h1{ 
         font-family: 'Avenir',Helvetica, Arial, sans-serif; 
         font-size: 60px; 
         text-align: center; 
         color: #2c3e50; 
         margin-top: 60px; 
      } 
   </style> 
</body> 
</html> 
```

2. Open the file in the browser.

![](./images/vue-img01.png)

This example loads the Vue.js framework from a Content Distribution Network (CDN). When the index.html file is opened in the browser, the browser accesses the specified URL and downloads the Vue.js JavaScript file:

```html
<script src=https://unpkg.com/vue@3></script> 
```

In the `<body>` section og the HTML file, a `<div>` elment with the ID "vue-app" is created. This element acts as a placeholder for the Vue.js application.

```html 
<div id="vue-app"> 
    <h1>{{text}}</h1> 
</div> 
```

Inside this `<div>`, we create a header `<h1>`, and its contents is defined using doule curly braces and a text variable. This representation is called mustache syntax.

Still within the body of the page, we define a `<script>` tag where we create a view model (vm) that describes the state (data values) of the model, and we mount the Vue application to the placeholder identified by "#vue-app".

```html
<script> 
    const vm=Vue.createApp({ 
        data() { 
            return { 
                text:'Welcome to the Vue.js workshop!' 
            } 
        } 
    }) 
    vm.mount('#vue-app') 
</script> 
```

Our view model contains only one state variable: text.

We can freely use the \<style> tag to define the application's styles.

```html
<style> 
    h1{ 
        font-family: 'Avenir',Helvetica, Arial, sans-serif; 
        font-size: 60px; 
        text-align: center; 
        color: #2c3e50; 
        margin-top: 60px; 
    } 
</style> 
```

With a text editor and a solid understanding of JavaScript, CSS and Vue.js, it's possible to build an SPA using the various debugging tools provided by web browsers.

However, front-end applications are often complex, and in many cases, we need to rely on third-party libraries.

For this reason, it becomes important to automate the build process to deploy, manage and control library versions, and support collaborative development through a modular architecture. Such an approach allows developers to reuse previously created and tested components, improving productivity and maintainability.

## Creating a front-end project using Vue.js

Vite (from the French “vite”, meaning fast) is an open-source build tool for JavaScript applications, also developed by Evan You.

To create a project using Vite, first create a working directory.

Open a terminal and navigate to this working directory.

```cmd
npm create vue@latest 
```

During the execution of this command, it may be necessary to install additional packages, in this case the create-vue package. If prompted, respond with Y (Yes) to proceed with the package installation.

![](./images/vue-img02.png)

Next, enter the project name: my-vue-app.

Then, select the following options:

![](./images/vue-img03.png)

Press enter.

Select Cypress for end-to-end testing.

![](./images/vue-img04.png)

Press enter.

Do not select experimental features. Press enter.

![](./images/vue-img05.png)

Select No, so that a sample application is created.

![](./images/vue-img06.png)

Press enter.

Your application has been created.

![](./images/vue-img07.png)

Navigate to the project directory:

```cmd
cd my-vue-app
```

Install the project dependencies:

```cmd
npm install
```

Format the source code using Prettier:

```cmd
npm run format
```

Since we are going to use a style preprocessor, install the preprocessor dependency: 

```cmd
npm install -D sass-embedded 
```

Run the application: 

```cmd
npm run dev
```

![](./images/vue-img08.png)

Open the following URL in your preferred web browser: http://localhost:5173.

![](./images/vue-img09.png)

## Vue.js project folder structure

Open the newly created project in VS Code. 

![](./images/vue-img10.png)

![](./images/vue-img11.png)

Make sure to install the necessary extensions for editing Vue.js project:

- Install JavaScript and Vue.js development extensions

Some folders are generated automatically by the system, such as node_modules, .vscode, and dist. These folders should not be modified.

The files located in the project root directory, with the exception of index.html, are configuration files.

The public folder is used to store files that should be copied directly into the production build.

The cypress folder contains the configurations of the end-to-end testing.

The src folder is the main working directory for the developer.

![](./images/vue-img12.png)

In this folder, there are two important files:

- main.js: application execution file. This file is responsible for creating the Vue instance, importing packages, and loading and configuring plugins and components.

- App.vue: the root Vue component, which serves as the main container for the entire Vue application.

The assets folder is used to store images, videos, and PDF files that will be copied into the production build during the application packaging process.

The components folder contains the reusable components available to the application. Inside this folder, there is a __tests__ directory where unit tests are defined.

The router folder contains Vue Router (vue-router) configuration files, which are required to define navigation routes for users. This is critical for managing application complexity as it grows.

The stores folder is used by Pinia to create and manage shared application state.

The views folder also contains Vue components. The difference between this folder and the components folder is that components stores small, reusable components, while views stores page-level components that are associated with routing.

## Creating a new component 

### First Version of the LeapsReport Component

Since Vue components are rendered as HTML elements, we name components using PascalCase and two words. Because the component is named LeapsReport, its corresponding HTML tag will be `<leaps-report>`. This convention prevents naming conflicts with native HTML tags.

In Vue, each component is defined in a single file, known as an Single File Component (SFC). In our example, the file will be named LeapsReport.vue. Defining a component in a single file means that all HTML, JavaScript, and CSS related to the component are encapsulated within the same file, which simplifies component management and maintenance.

Create the LeapsReport.vue file inside the components folder.

Create the basic structure of the component, adding the tags `<template>`, `<script>` and `<style>`.

```html
<template></template> 
<script></script> 
<style lang=”scss”></style> 
```

The component implementation: 

```html
<template> 
    <div class="LeapsReport"> 
        <div class="header"> 
            <img class="avatar" src="https://i.pravatar.cc/40" /> 
            <div class="name">Reporter name</div> 
            <div class="reporterId">@reporterId</div> 
        </div> 
        <div class="report">Event xyz report</div> 
    </div> 
</template> 
<script setup></script>  
<style lang="scss"> 
    .LeapsReport{ 
        .header { 
            display: flex; 
            align-items: center; 
            margin-bottom: 8px;
        } 
        .avatar{ 
            border-radius: 50%; 
            margin-right: 12px; 
        } 
        .nome { 
            font-weight: bold; 
            margin-right: 8px; 
            color: white; 
        } 
    } 
</style> 
```
To display the new component, edit the TheWelcome.vue file and replace its content with the following:

```html
<script setup> 
    import LeapsReport from './LeapsReport.vue' 
</script> 
<template> 
    <LeapsReport></LeapsReport> 
</template> 
```

We import the component definition (the LeapsReport.vue file) and use the new component in the HTML template by including the `<LeapsReport>` tag.

Run the application by clicking Play in the NPM scripts section.

![](./images/vue-img13.png)

![](./images/vue-img14.png)

Open the following URL in your preferred web browser: http://localhost:5173.

![](./images/vue-img15.png)

### Second Version of the LeapsReport Component - using props

The first version of the LeapsReport component is static; we must define properties for the second version of the new component.

A component’s properties are public attributes of the component.

In the JavaScript section, we define a props object with the attributes reporterName, reporterId, avatarSrc, and report.

In the LeapsReport.vue file, edit the `<script>` tag.

```html
<script setup> 
    const props = defineProps({ 
        reporterName: String, 
        reporterId: String, 
        avatarSrc: String, 
        report: String 
    }); 
</script> 
```

And in the HTML section, the `<template>` tag also needs to be edited so that the previously static content makes use of the defined properties. Note the use of double curly braces (mustache syntax) to indicate that reporterName, reporterId, and report are variables and not literal values to be rendered. In the case of the avatarSrc property, we use a slightly different notation in the HTML `<img>` tag by placing a : before the src attribute.

```html
<template> 
    <div class="LeapsReport"> 
        <div class="header"> 
            <img class="avatar" src="avatarSrc" /> 
            <div class="name">{{reporterName}}</div> 
            <div class="reporterId">{{reporterId}}</div> 
        </div> 
        <div class="report">{{report}}</div> 
    </div> 
</template> 
```

Edit the file TheWelcome.vue and update the tag \<LeapsReport> input, defining the properties values.

```html
<template> 
    <LeapsReport 
        reporterName="Obi Wan" 
        reporterId="Obi Wan Id" 
        avatarSrc="https://i.pravatar.cc/40" 
        report="server out of service" 
    ></LeapsReport> 
</template> 
```

We can insert more `<LeapsReport>` tag:

```html
<template> 
    <LeapsReport 
        reporterName="Obi Wan" 
        reporterId="Obi Wan Id" 
        avatarSrc="https://i.pravatar.cc/40" 
        report="server out of service" 
    ></LeapsReport> 
    <LeapsReport 
        reporterName="Johny" 
        reporterId="1313" 
        avatarSrc="https://i.pravatar.cc/40" 
        report="server with only 6Gb RAM" 
    ></LeapsReport> 
</template> 
```

Each instance of a Vue component goes through a sequence of initialization steps when it is created. Associated with this lifecycle, there are several hooks that can be used to execute code.

The following figure shows the lifecycle of a Vue component. Having a good understanding of the component lifecycle is important to understand how Vue composes and renders pages.

![](./images/vue-img16.png)

Lifecycle hooks (https://vuejs.org/assets/lifecycle.MuZLBFAS.png)

We will modify the JavaScript code of our component so that, as soon as the component reaches the mounted state, the component properties are displayed in the console.

Modify the `<script>` section of the LeapsReport.vue file to:

```html
<script setup> 
    import { onMounted } from ‘vue’ 
    const props = defineProps({ 
        reporterName: String, 
        reporterId: String, 
        avatarSrc: String, 
        report: String 
    }); 
    onMounted(() => { 
        console.log('Instância do componente LeapsReport mounted') 
        console.log(props.reporterName) 
        console.log(props.reporterId) 
        console.log(props.report) 
    }) 
</script> 
```

Open the following URL in your preferred web browser.

Since the execution happens in the browser, open your browser’s developer tools (press F12) to view the console output.

In the Console tab, you will be able to see the log. As soon as the component is mounted in the page structure, the onMounted method is executed.

![](./images/img17.png)

### Third Version of the LeapsReport Component - component state

A component has public and private attributes. In this version of the LeapsReport component, we will define private attributes. The values of the public and private attributes of a component instance define its state.

To maintain good modularization during the development, usage, and maintenance of components, it is considered a good practice to keep all logic encapsulated within the `<script>` section, keeping the HTML clean.

The private reactive data of a component instance defines its state. In Vue.js, this data is divided into two types: Refs and Reactive:

- Refs: use primitive types such as strings, numbers, booleans, arrays, and objects.

- Reactive: use only objects and arrays; primitive types are not allowed.

#### LeapsReport with Refs

In this new version, we will implement behavior in our component. With this implementation, the component can be selected through a mouse click. To do this, we must:

- Define a private attribute named selected.

- Specify a style for a selected component.

- Change the value of selected when the component is clicked.

To use Refs, we need to import their definition from the vue package and then define a selected attribute of type ref, which we will initialize with false. To track changes to the value of the selected attribute, we implement another hook, onBeforeUpdate().

```html
<script setup> 
    import { onMounted, onBeforeUpdate, ref } from 'vue' 
    const selected = ref(false) 
    const props = defineProps({ 
        reporterName: String, 
        reporterId: String, 
        avatarSrc: String, 
        report: String, 
    }) 
    onBeforeUpdate(() => { 
        console.log('LeapsReport component instance before updated') 
        console.log('selected:' + selected.value) 
    }) 
    onMounted(() => { 
        console.log('LeapsReport component instance mounted') 
        console.log('selected:' + selected.value) 
        console.log(props.reporterName) 
        console.log(props.reporterId) 
        console.log(props.report) 
    }) 
</script> 
```

We define a style for the component when it is in the selected state (selected = true). We use SCSS syntax from Sass, where the & symbol is replaced by the component name. Without SCSS, we would write .LeapsReport__selected instead of &__selected.

```html
<style lang="scss"> 
    .LeapsReport { 
        &__selected { 
            border: green solid 2px; 
        } 
        .header { 
            display: flex; 
            align-items: center; 
            margin-bottom: 8px; 
        } 
        .avatar { 
            border-radius: 50%; 
            margin-right: 12px; 
        } 
        .nome { 
            font-weight: bold; 
            margin-right: 8px; 
            color: rgb(3, 10, 136); 
        } 
    } 
</style> 
```

Note that we only surround the component with a green border when it is selected.

In the HTML (`<template>` tag), we modify the LeapsReport component. We add the LeapsReport__selected class and implement the @click event.

It is important to note that the : allows us to dynamically assign a value to the class attribute of the HTML `<div>` tag. In this case, the LeapsReport__selected value is applied only if selected is true.

```html
<template> 
    <div 
    class="LeapsReport" 
    :class="{ LeapsReport__selected: selected }" 
    @click="selected = !selected" 
    > 
        <div class="header"> 
            <img class="avatar" :src="avatarSrc" /> 
            <div class="nome">{{ reporterName }}</div> 
            <div class="reporterId">{{ reporterId }}</div> 
        </div> 
        <div class="report">{{ report }}</div> 
    </div> 
</template> 
```

Executing the application, we have the following result:

![](./images/img18.png)

![](./images/img19.png)

#### List of Reports – Using Reactive

We will modify the TheWelcome.vue component so that it works with an array of reports. In this component, we will use Reactive.

In the `<script setup>` section, we import reactive from the vue package and declare a reactive attribute of type array named reports with two entries.

```html
<script setup> 
    import { reactive } from 'vue'; 
    import LeapsReport from './LeapsReport.vue' 
    const reports = reactive([ 
        {  
            reporterName: "Obi Wan", 
            reporterId: "Obi Wan Id", 
            avatarSrc: "https://i.pravatar.cc/40", 
            report: "server out of service" 
        }, 
        { 
            reporterName: "Johny", 
            reporterId: "1313", 
            avatarSrc: "https://i.pravatar.cc/40", 
            report: "server with only 6Gb RAM" 
        } 
    ]); 
</script> 
```

In the `<template>` section, we define the LeapsReport component properties dynamically using :. The value of each property is now obtained from an array of objects.

```html
<template> 
    <LeapsReport 
        :reporterName="reports[0].reporterName" 
        :reporterId="reports[0].reporterId" 
        :avatarSrc="reports[0].avatarSrc" 
        :report="reports[0].report" 
    ></LeapsReport> 
    <LeapsReport 
        :reporterName="reports[1].reporterName" 
        :reporterId="reports[1].reporterId" 
        :avatarSrc="reports[1].avatarSrc" 
        :report="reports[1].report" 
    ></LeapsReport> 
</template> 
```

The HTML code of the component no longer contains hardcoded values.

![](./images/img20.png)

### Creating a Header

#### Reorganizing the project

In this section we are going to refactor the project.

##### Removing unused files

In the components folder, remove the files:

- HelloWorld.vue
- WelcomeItem.vue

In the views folder, remove the files:

- AboutView.vue

##### Change the basic application structure

Modify the App.vue file ot the following content (we have not created the TheHeader.vue component yet, this will be done in the next section).

```html
<script setup> 
    import { RouterLink, RouterView } from 'vue-router' 
    import TheHeader from './components/TheHeader.vue' 
</script> 
 
<template> 
    <TheHeader /> 
    <RouterView /> 
</template> 
 
<style scoped></style> 
```

Here, we indicate that the application will render the `<TheHeader>` component (which we will define shortly) and the page corresponding to the current route (the component located in the views folder).

Modify the index.js file located in the router folder to the following content:

```js
import { createRouter, createWebHistory } from 'vue-router' 
import HomeView from '../views/HomeView.vue' 
 
const router = createRouter({ 
  history: createWebHistory(import.meta.env.BASE_URL), 
  routes: [ 
    { 
      path: '/', 
      name: 'home', 
      component: HomeView, 
    }, 
  ], 
}) 
 
export default router
```

In this index.js file, we define the pages of the Vue application. In this case, we will keep only the \ path, named home, which will render the HomeView component defined in the HomeView.vue file inside the views folder.

##### Semantic adjustments 

The component that renders the list of reports is The Welcome. We will make a semantic adjustment to the component name.

Rename the TheWelcome.vue file to ListReport.vue.

Modify the HomeView.vue component located in the views folder to the following content:

```html
<script setup> 
    import ListReport from '../components/ListReport.vue' 
</script> 
 
<template> 
    <main> 
        <ListReport /> 
    </main> 
</template> 
```

#### Creatinh the TheHeader component

Create a component named TheHeader. To do this, create a file called TheHeader.vue in the components folder.

```html
<template> 
    <header> 
        <img src="@/assets/mackleaps.png" /> 
        <h1>Nova Zelando</h1> 
        <a href="#"> 
            Welcome 
            <span v-text="reporterName"></span> 
        </a> 
    </header> 
</template> 

<script setup> 
    import { ref } from 'vue' 
    const reporterName = ref('Mackleaps JR') 
</script> 
 
<style lang="scss"> 
    header { 
        display: flex; 
        align-items: center; 
        justify-content: space-between; 
        grid-column-start: 1; 
        grid-column-end: 3; 
        margin-bottom:24px;
        a span { 
            font-weight: bold; 
        } 
    } 
</style>
```

Note that in the HTML template we use the `<v-text>` directive. This Vue.js directive replaces the element’s innerText with the value of the specified JavaScript variable, in this case reporterName.

We can also use the variable directly with double curly braces (mustache syntax).

Locate the Mackleaps logo file (mackleaps.png) and copy it into the assets folder.

Locate the Mackleaps icon file (mackleaps.ico), copy it into the public folder, and rename it to favicon.ico (if a file named favicon.ico already exists, delete it first, then rename mackleaps.ico to favicon.ico).

The new application layout will be:

![](./images/img21.png)

### Tracking the actions taken to handle reported incidents

Reported incidents must have updates related to the actions taken by those responsible.

Each report must have an associated list of updates.

To render the updates, we will create a component called LeapsReportAtualizacoes.vue. It would not make sense to display all updates for all reports on the page; initially, we will display only the reports, and for each report we will render a button to show or hide its updates.

Create the LeapsReportAtualizacoes.vue component in the components folder with the following content.

```html
<template> 
    <div> 
        <p>Comments:</p> 
        <div v-for="(atualizacao, index) in atualizacoes"> 
            <strong>Atualizacao número {{index}}</strong> 
            <p>{{ atualizacao }}</p> 
        </div> 
    </div> 
</template> 
 
<script setup > 
    const props = defineProps({ 
        atualizacoes: Array 
    }) 
</script> 
 
<style lang="scss"> </style> 
```

In this component, we use another Vue directive, v-for, which is used to iterate over a list of elements.

This component exposes a property called atualizacoes, which is an array.

We will include this new component in the LeapsReport.vue component, which will now have the following content.

```html
<template> 
    <div 
        class="LeapsReport" 
        :class="{ LeapsReport__selected: selected }" 
        @click="selected = !selected" 
    > 
        <div class="header"> 
        <img class="avatar" :src="avatarSrc" /> 
        <div class="nome">{{ reporterName }}</div> 
        <div class="reporterId">{{ reporterId }}</div> 
    </div> 
    <div class="report">{{ report }}</div>
    <button 
        v-show="atualizacoes.length > 0" 
        @click="showAtualizacoes = !showAtualizacoes" 
        >Mostra Atualizacoes
    </button> 
    <LeapsReportAtualizacoes 
        v-if="showAtualizacoes" 
        :atualizacoes="atualizacoes" 
    /> 
    </div> 
</template> 
 
<script setup> 
    import { ref } from 'vue'; 
    import LeapsReportAtualizacoes from './LeapsReportAtualizacoes.vue'; 
    const selected = ref(false) 
    const props = defineProps({ 
        reporterName: String, 
        reporterId: String, 
        avatarSrc: String, 
        report: String, 
        atualizacoes: Array 
    });
</script> 
 
<style lang="scss"> 
.LeapsReport { 
    &__selected { 
        border: green solid 2px; 
    } 
    .header { 
        display: flex; 
        align-items: center; 
        margin-bottom: 8px; 
    } 
    .avatar { 
        border-radius: 50%; 
        margin-right: 12px; 
    } 
    .nome { 
        font-weight: bold; 
        margin-right: 8px; 
        color: rgb(3, 10, 136); 
    } 
} 
</style>
```

Some important points need to be highlighted.

We added a button that is displayed only if the list of updates has at least one entry (that is, the length of the updates array is greater than 0), using the Vue v-show directive, which conditionally renders HTML elements.

When the button is clicked, we change the value of the showAtualizacoes variable. This variable is used in the LeapsReportAtualizacoes tag to control its visibility using the Vue v-if directive, where we assign to the atualizacoes property of LeapsReportAtualizacoes the updates associated with LeapsReport.

We also added an array called atualizacoes to the properties of the LeapsReport component.

Finally, to render reports, we need to update the ListaReport component, where we create the list of reports and define how they are rendered.

```html
<script setup> 
    import { reactive } from 'vue' 
    import LeapsReport from './LeapsReport.vue' 
    const reports = reactive([ 
        { 
            reporterName: 'Obi Wan', 
            reporterId: 'Obi Wan Id', 
            avatarSrc: 'https://i.pravatar.cc/40', 
            report: 'server out of service', 
            atualizacoes: [ 
                "tests were carried out, and the server is indeed offline", 
                "server still out of service" 
            ], 
        }, 
        { 
            reporterName: 'Johny', 
            reporterId: '1313', 
            avatarSrc: 'https://i.pravatar.cc/40', 
            report: 'server with only 6Gb RAM', 
            atualizacoes: [ 
                "the server was acquired with only 6 GB of RAM", 
                "there is no forecast for acquiring a memory expansion" 
            ], 
        }, 
    ]) 
</script> 
<template> 
    <LeapsReport 
        :reporterName="reports[0].reporterName" 
        :reporterId="reports[0].reporterId" 
        :avatarSrc="reports[0].avatarSrc" 
        :report="reports[0].report" 
        :atualizacoes="reports[0].atualizacoes" 
    ></LeapsReport> 
    <LeapsReport 
        :reporterName="reports[1].reporterName" 
        :reporterId="reports[1].reporterId" 
        :avatarSrc="reports[1].avatarSrc" 
        :report="reports[1].report" 
        :atualizacoes="reports[1].atualizacoes" 
    ></LeapsReport> 
</template> 
```

The final result must be:

![](./images/img22.png)

![](./images/img23.png)

## Activity

Update the ListaReport.vue component so that it uses the v-for directive in the HTML section.

This adaptation consists of modifying the content in the `<template>` area of the file. In this section, it is necessary to create a loop using the v-for directive during the construction of the LeapsReport component.

Answer:

```html
<template> 
    <LeapsReport 
        v-for="(report) in reports" 
        :reporterName="report.reporterName" 
        :reporterId="report.reporterId" 
        :avatarSrc="report.avatarSrc" 
        :report="report.report" 
        :atualizacoes="report.atualizacoes" 
    ></LeapsReport> 
</template> 
```
