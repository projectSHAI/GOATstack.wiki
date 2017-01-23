#What is Yeoman?
The [Yeoman Generator]() is a command line interface which we utilize to create boilerplate for extending the stack with user defined file names and parameters. 

#Getting started

##Installing Stack Yeoman

```sh
$ npm install -g yo generator-goatstack
```

#Using Yeoman to build the stack

```sh
$ mkdir [appName] && cd [appName]
$ yo goatstack [name?]
```

_**NOTE**: generator will prompt for the appName, description, keywords to initialize the stack template_

##Available Yeoman commands

* Component
  * `yo goatstack:component [name?]`
    * creates component & component.spec in new component folder (named after name)
    * connects the component to the main.module; adds import and declaration lines

* Directive
  * `yo goatstack:directive [name?]`
    * creates new directive template in the directives folder
    * **NOTE: You must connect the directive to the scope you want it to belong to**

* Pipe
  * `yo goatstack:pipe [name?]`
    * creates new pipe template in the pipes folder
    * **NOTE: You must connect the pipe to the scope you want it to belong to**

* Service
  * `yo goatstack:service [name?]`
    * creates new service template in the services folder
    * **NOTE: You must connect the service to the scope you want it to belong to**

* Actions
  * `yo goatstack:action [name?]`
    * creates new actions template in the actions folder
    * **NOTE: You must connect the actions to the scope you want it to belong to**

* Store Item
  * `yo goatstack:action [name?]`
    * creates new initial-state, reducer, reducer.spec, transformers, and types templates in a new attribute folder in the store folder
    * connects the store-item to the IAppState; adds the import, store attribute, and reducer to store index.js

* Endpoint
  * `yo goatstack:endpoint [name?]`
    * creates new controller, integration, model, routes, and spec templates in a new endpoint folder in the server api folder
    * connects the endpoint to the router.js file

* Segment
  * `yo goatstack:segment [name?]`
    * creates new segment folder to organize your application
    * creates first component inside the new segment reflecting the segment name
    * this component get connected to the main.module