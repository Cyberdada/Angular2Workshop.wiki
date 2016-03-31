# Angular 2

![](https://angular.io/resources/images/devguide/architecture/overview2.png)

[https://angular.io/docs/ts/latest/guide/architecture.html](https://angular.io/docs/ts/latest/guide/architecture.html)

* Module
* Component
* Template
* Metadata
* Data Binding
* Directive



* Service
* Dependency Injection
* Routing

# WHY ? 

# Some history





## Installation


Install nodejs -Latest and greatest. We will not be using Node itself, but we will be using its excellent package manager, npm.

[https://nodejs.org/en/](https://nodejs.org/en/)  
 

[Clone repository](https://help.github.com/articles/cloning-a-repository/)
 
open up a cmd window 
type 

`npm install`

The package manager will now chew through the file called package.json, It has all the dependencies you need.
If there are any problems, a proxy setting is probably needed.


After this you should have a Typescript compiler installed. 
Let's try it out and verify...

`tsc -v`

should give you 
Version 1.8.9 

if not, type 
`where tsc`

It seems that every installation of tsc adds a line to the Path system variable and if you have installed it previously you could have another installation lurking. If so, you need to edit the path so it' pointing to the tsc compiler you just installed, it should be in %user%\AppData\Roaming (on windows.)  


##Visual Studio Code tips
Ctrl + P to quickly switch between files
hide js files.

 For TypeScript, you can exclude generated JavaScript for TypeScript files with: "**/*.js": {"when": "$(basename).ts"}.

## Angular cli and Angular 2 Seed
[angular cli](https://github.com/angular/angular-cli#usage)

In my opinion the hardest thing in Angular 2 is setting up the environment. Of course there are tools for that. One is called Angular Command Line Interface aka Angular CLI. It's currently in pre alpha, and for now, personally I find it easier to scaffold my own code. You should check it out though. :)

There is also a seed project <https://github.com/mgechev/angular2-seed>

## Hello worldy
app.ts
```Typescript
import {Component} from 'angular2/core;
import {bootstrap} from 'angular2/platform/browser;


// Annotation section
@Component({
  selector: 'my-app',
  template: '<h1>Hello {{name}}</h1>'


export class MyAppComponent {
  name: string;
  constructor() {
    this.name = 'World';
  }
}

bootstrap(MyAppComponent);
```



	


**Component** is an annotation that the MyAppComponent class will be annotated with.

app.html
```html
	<html>
	  <head>
	    <title>Angular 2 Quickstart</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/es6-shim/0.35.0/es6-shim.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/systemjs/0.19.20/system-polyfills.js"></script>
    <script src="https://npmcdn.com/angular2@2.0.0-beta.12/es6/dev/src/testing/shims_for_IE.js"></script>   
    
    <script src="https://code.angularjs.org/2.0.0-beta.12/angular2-polyfills.js"></script>
    <script src="https://code.angularjs.org/tools/system.js"></script>
    <script src="https://npmcdn.com/typescript@1.8.9/lib/typescript.js"></script>
    <script src="https://code.angularjs.org/2.0.0-beta.12/Rx.js"></script>
    <script src="https://code.angularjs.org/2.0.0-beta.12/angular2.dev.js"></script>

    <!-- 2. Configure SystemJS -->
    <script>
      System.config({
        transpiler: 'typescript', 
        typescriptOptions: { emitDecoratorMetadata: true }, 
        packages: {'app': {defaultExtension: 'ts'}} 
      });
      System.import('app/main')
            .then(null, console.error.bind(console));
    </script>
	  </head>
	  <body>
	    <!-- The app component created in app.ts -->
	    <my-app></my-app>
	    <script>System.import('app');</script>
	  </body>
	</html>
```
The app component is called the root component, the entry for your application

## Second app, add data

Edit **app.ts**

	class MyAppComponent {
	  name: string;
	  avengers : Array<string>;
	  constructor() {
	    this.name = 'Bear2';
	    this.avengers = ["captain america", "Hulk", "Thor"];
	    
	  }
	}

1) we added a reference to a list **avengers**

2) we initialized it with 3 items

3) Edit the template to loop a list

	  template: `
	  <p>My name: {{ name }}</p>
	  <p>Friends:</p>
	  <ul>
	     <li *ngFor="#name in avengers">
	        {{ name }}
	     </li>
	  </ul>
	`

Whats new here is the for loop starts with
 
1) *ngFor

2) to loop the items you type
**#name** **of** avengers

\#name is an inline variable 

