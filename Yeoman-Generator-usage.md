#What is Yeoman?
The [Yeoman Generator]() is a command line interface which we utilize to create boilerplate for extending the stack with user defined file names and parameters. 

#Getting started

##Installing Yeoman

##Using Yeoman to build the stack

##Available Yeoman commands

* Component
  * `yo goat-stack component [name?]`
    * creates component & component.spec in new component folder (named after name)
    * connects the component to the app.module; adds import and declaration lines

* Directive
  * `yo goat-stack directive [name?]`
    * creates new directive template in the directive folder
    * **NOTE: You must connect the directive to the scope you want to use**

* Pipe

  * `yo goat-stack pipe [name?]`

* Service

  * `yo goat-stack service [name?]`

* Actions

  * `yo goat-stack action [name?]`

* Store Item

  * `yo goat-stack action [name?]`

* Endpoint

  * `yo goat-stack endpoint [name?]`