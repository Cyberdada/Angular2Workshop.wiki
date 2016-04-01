# Welcome to the Angular 2 Workshop - Get used to the future now!

"Angular 2.0. It is essentially a re-imagining of AngularJS for the **modern** web"

 -- Rob Eisenberg, Angular 2.0 core team (before he left and created Aurelia)  

***



Angular was built to leverage the state of the JS world as it looked six years ago.

Much has happened since then. Angular 2 embraces the future of web development. 
Module loaders, Typescript, Webcomponents, Rxjs and applications that run on all platforms.
<br /><br />
More reading about the core concepts of Angular 2
<http://victorsavkin.com/post/118372404541/the-core-concepts-of-angular-2>

 

There is a pretty good overview of the architecture here: <br />
<https://angular.io/docs/ts/latest/guide/architecture.html>  

Enough of the sales talk....

Basically an Angular 2 application is a set of components that form a component tree. The Tree is connected to the world via services. Information trickles in towards the root via events, and out to the root via attributes. The Components are represented by html tags. 

Take a look at an Angular 2 <a href="https://angular.io/resources/live-examples/quickstart/ts/plnkr.html" target="_blank">Hello World</a>

This is as simple as it can get in Angular 2. The only thing intimidating here is the html file with all it's imports. The html tag called \<my-app\> is resolved and replaced by the template defined in app.component.ts
 