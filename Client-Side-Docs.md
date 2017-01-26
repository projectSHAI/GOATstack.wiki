##Welcome to the Client side!

###Technologies you will use:
* [Angular2](https://angular.io/)     - Google's front-end Framework
* [Redux](http://redux.js.org/)        - A scale-ability framework inspired by Flux which handles all our data flow in the frontend.
* [Immutable JS](https://facebook.github.io/immutable-js/) - A data modeling library which preps our data for optimal compatibility with Redux principles.
* [Socket IO](http://socket.io/)    - A real-time engine which serves to the user without the need for a browser to refresh.

##Key Concepts which are embraced:

* MVC:
* Immutability:
* Many-to-one relationships:
* Dependency Injection:
* Live-reload:
* Two way data binding:

##Files you will be making:

#Angular2

##Components:

Location: `root/app/components/`

####File Structure
```
.
├── components
│   ├── component-name
│   │   ├── component-name.component.html
│   │   ├── component-name.component.scss
│   │   ├── component-name.component.ts
```

* ####component-name
 * This is the folder which houses all the component files
* ####component-name.component.html
 * This is the component template, it uses [template syntax](https://angular.io/docs/ts/latest/guide/template-syntax.html) to scaffold out the html of the component
* ####component-name.component.scss
 * This is the components stylesheet. We decided to use SCSS for the capability to use [angular material 2](https://github.com/angular/material2) 
* ####component-name.component.ts
 * This is the component file which hosts all of the components functionality. It is what the stylesheet and html template listed above hook to.

##Directives:

Location: `root/app/directives/`

####File Structure
```
.
├── directives
│   ├── directive-name.directive.ts
```

##Services:

Location: `root/app/services/`
####File Structure
```
.
├── services
│   ├── service-name.service.ts
```

##Pipes:

Location: `root/app/pipes/`

####File Structure
```
.
├── pipes
│   ├── pipe-name.pipe.ts
```

##Assets:

Location: `root/app/assets/`

####File Structure
```
.
├── assets
│   ├── asset-name.extension
```

#Redux

##Actions:

Location: `root/app/actions/`

####File Structure
```
.
├── actions
│   ├── action-name
│   │   ├── action-name.actions.spec.ts
│   │   ├── action-name.actions.ts
```

##The Store:

Location: `root/app/store/`

####File Structure
```
.
├── store
│   ├── store-item-name
│   │   ├── name.initial-state.ts
│   │   ├── name.reducer.spec.ts
│   │   ├── name.reducer.ts
│   │   ├── name.transformers.ts
│   │   ├── name.types.ts
│   │   ├── index.ts
│   ├── index.ts
```
