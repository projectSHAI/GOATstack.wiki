# Welcome to GOATstack!

<a name="allTech"></a>
# Technologies used to build the GOATstack
<a name="tech"></a>
## Main Technologies

The GOATstack is the aggregate of: 
* zero to many databases
* a server
* APIs for server-client & 3rd party communication
* a front end
>Within each of the above points comes several packages/libraries/frameworks; each was chosen with one or all of the following in mind: development QOL, security, scale-ability, speed, stability, and consistency.


The GOATstack has been built to give you an organized and efficient way to start developing secure web apps for a variety of use cases with scale-ability and efficiency in mind. Expanding upon the ideas of [MeanJS](https://github.com/meanjs/mean) and [AngularFullstack](https://github.com/angular-fullstack/generator-angular-fullstack).

## Let's dive in!
## Databases
#### MongoDB
[MongoDB](https://www.mongodb.com/) is an open sourced database which uses a flexible document data model, similar to JSON. Instead of using tables and rows, MongoDB uses key-value pairs to achieve fast, and efficient querying capabilities. This flexibility allows development teams to evolve the data model rapidly as their application requirements change. 

Sharding can be troublesome at times, however, if the amount of nodes in your project is relatively stable this is a non issue, and should not detract from the value provided by this Document DB

MongoDB uses WiredTiger as their default storage engine. WiredTiger uses MultiVersion Concurrency Control (MVCC) and will continue to mature over time which will give meaningful gains to the end user.

Read the [MongoDB documentaion](https://docs.mongodb.com/) in order to get a better understanding to how this document database can benefit your team!

<a href="https://www.mongodb.com/mongodb-architecture">
  <img alt="MongoDB Architecture" src="https://www.mongodb.com/assets/images/products/nexus-architecture.png" width="100%">
</a>

> The architecture, and core concepts behind MongoDB

### Apache Cassandra
[Apache Cassandra](http://cassandra.apache.org/) is a NoSQL database which scales linearly and boasts 100% up-time. This database is should be considered when scalability and availability are of importance to your project.

With zero fault tolerance this database is a good choice for handling mission critical data.
Another positive is that Apache Cassandra can scale in real time to meet the traffic demands of your application ramping up to keep up in the busy season or during unexpected spikes in traffic without breaking a sweat. Apache Cassandra can also scale down during slow periods so you don't have to pay for unused resources.

If an enterprise solution is necessary then [DataStax Enterprise](https://www.datastax.com/products/datastax-enterprise) should be taken into consideration.

### SQL databases
If the websites data-set is medium in size, and scale-ability is not an issue then SQL solutions are a viable choice. 

SQL databases offer valuable functionality such as [joins](https://www.w3schools.com/sql/sql_join.asp) and [ACID](https://msdn.microsoft.com/en-us/library/aa480356.aspx) compliance

The SQL databases we offer through the GOATstack [generator](https://github.com/JCThomas4214/GOAT-yeoman) are as follows
PostgreSQL
* MySql
* MariaDB
* SQLite
* MSSQL

### Is your database not on here?

That is fine, integrating your preferred database with the stack is just as easy as any other Node.js project, and if you feel like contributing you can submit a [pull request](https://github.com/projectSHAI/GOATstack/pulls) with your additions!

## Server
### NodeJS
Node.js is a javascript server that is runtime built and runs on [Chrome's V8 Javascript engine](https://developers.google.com/v8/)

We chose Node.js for two reasons:

1. Node.js uses something called the event-driven model; it is a non-blocking I/O model, which is depicted below.
2. Node.js uses [npm](https://www.npmjs.com/), which is the largest package ecosystem in the world. This means there are countless open sourced libraries your team can capitaliize on to accomplish your goals and realize your visions.

  <img alt="The EventDriven model" src="http://image.slidesharecdn.com/nodejsslideshare-121104022408-phpapp01/95/nodejs-event-driven-concurrency-for-web-applications-51-638.jpg?cb=1351996088" width="100%">

> Read the [Node.js documentation](https://nodejs.org/en/docs/) in order to get a better understanding on how to utilize this server to make your website lightweight and efficient.

## APIs
### Express.js
Express.js is a web application framework for NodeJS. This framework comes with a robust set of HTTP utility's and middleware aimed at helping you develop stable, efficient, and predictable API's quickly and easily. This framework takes the focus off of boilerplate code, and let's the developer focus on more important design aspects such as data flows.

Read the [Express.js documentation](http://expressjs.com/en/api.html)  in order to get a better understanding on how to responsibly manage and direct data from one point to another in a secure and efficient manner.

<img alt="Express Middleware Pattern" src="http://image.slidesharecdn.com/introtonode-140914093424-phpapp01/95/intro-to-nodejs-14-638.jpg?cb=1410687757" width="100%">

> Above is a visual representation of the HTTP data-flow which gets filtered, altered, and/or sanitized before it reaches the main task created by you.

## Front End
### Angular
Angular is a front end framework which aims to close the gap between native application and website.

Read the [Angular documentation](https://angular.io/docs/ts/latest/) in order to get a better understanding on how to create a seamless user experience which feels more like a native app.

<a href="https://angular.io/docs/ts/latest/guide/architecture.html">
  <img alt="Angular2 Architecture" src="https://angular.io/generated/images/guide/architecture/overview2.png" width="100%">
</a>

> Angular focuses on a modular design pattern which utilizes modules and components to organize the client code. This increases predictability and ease of testing at the expense of flexibility. This is accomplished by their eight main building blocks which are defined in the above info-graphic; click on the image to learn more.

<a name="libs"></a>
## Integrated Libraries and Modules

[![Redux Logo][Redux]](http://redux.js.org/)[![Immutable Logo][Immutable]](https://facebook.github.io/immutable-js/)[![SocketIO Logo][SocketIO]](http://socket.io/)[![Mongoose Logo][Mongoose]](http://mongoosejs.com/)[![Passport Logo][Passport]](http://passportjs.org/)[![Jasmine Logo][Jasmine]](http://jasmine.github.io/)[![Karma Logo][Karma]](https://karma-runner.github.io/1.0/index.html)[![Protractor Logo][Protractor]](http://www.protractortest.org/#/)
___

GOAT includes the [Redux](http://redux.js.org/) architechture, [Immutable](https://facebook.github.io/immutable-js/) data structuring, [SocketIO](http://socket.io/), [Mongoose](http://mongoosejs.com/), [Passport](http://passportjs.org/), [Jasmine](http://jasmine.github.io/), [Karma](https://karma-runner.github.io/1.0/index.html), and [Protractor](http://www.protractortest.org/#/) out of the box. These extra libraries have been added to address common boilerplate needs; such as server and client testing, user login, authentication, and communication between client and server, etc.

### Redux
__What it does:__ "Redux is a state management library with minimal API but completely predictable behavior, so it is possible to implement logging, hot reloading, time travel, universal apps, record and replay, without any buy-in from the developer." - [Redux](http://redux.js.org/) 

__Why we use it:__ Redux is an invaluable tool which makes client components scale seamlessly in Angular2. Redux accomplishes this by restructuring the flow of data in Angular2 applications; Instead of Angular2's [many-to-many](https://en.wikipedia.org/wiki/Many-to-many_(data_model)) component relationships Redux creates a focal point (the store) which changes the flow of data to [many-to-one](https://en.wikipedia.org/wiki/One-to-many_(data_model)) and then [one-to-many](https://en.wikipedia.org/wiki/One-to-many_(data_model)). Instead of data flowing from parent to child, grand-child, and great-grand-child components and vice-versa through hard coded `@input` and `@output` decorators which make it hard to reuse comoponents Redux acts as a middleman. All components that nee to consume data will now receive this data from the store. Any Components which update data will now send this updated data to the store as well. 

### Immutable
__What it does:__ "Immutable data cannot be changed once created, leading to much simpler application development, no defensive copying, and enabling advanced memoization and change detection techniques with simple logic. Persistent data presents a mutative API which does not update the data in-place, but instead always yields new updated data." - [Immutable](https://facebook.github.io/immutable-js/)

__Why we use it:__ With Immutable data we can be confident in the behavior of our application. Predictability leads to better modelling, and less unintentional hard to identify bugs. With Immutibility we can also take better control over data leaks, and have an easier time managing the [heap](http://apmblog.dynatrace.com/2015/11/04/understanding-garbage-collection-and-hunting-memory-leaks-in-node-js/)

### SocketIO
__What it does:__ "Socket.IO enables real-time bidirectional event-based communication.
It works on every platform, browser or device, focusing equally on reliability and speed." - [Socket IO](http://socket.io/)

__Why we use it:__ Socket IO takes the web one step closer to the territory of native applications. It gives our users the capability of seeing update information on the website without the need to reload the page. It also gives users the ability to interact with other users in real time, utilizing technologies like live chat.

### Mongoose
__What it does:__ "Mongoose provides a straight-forward, schema-based solution to model your application data. It includes built-in type casting, validation, query building, business logic hooks and more, out of the box." - [Mongoose](http://mongoosejs.com/)

__Why we use it:__ Mongoose is a framework that makes modeling MongoDB Documents a breeze. Mongoose handles a majority of the boilerplate needed in schema design letting the developer concentrate on more important concepts.

### Passport
__What it does:__ "Passport is authentication middleware for Node.js. Extremely flexible and modular, Passport can be unobtrusively dropped in to any Express-based web application. A comprehensive set of strategies support authentication using a username and password, Facebook, Twitter, and more." -  [Passport](http://passportjs.org/)

__Why we use it:__ We decided to use Passport due to its modular architecture its sole purpose is authentication, and it seperates all other concerns delegating them to the application. This makes Passport maintainable, and keeps code clean. Also, passport has a variety of over 300 different authentication strategies, meaning developers will not be limited on how they authenticate their users.

### Jasmine
__What it does:__ "Jasmine is a behavior-driven development framework for testing JavaScript code. It does not depend on any other JavaScript frameworks. It does not require a DOM. And it has a clean, obvious syntax so that you can easily write tests." - [Jasmine](https://jasmine.github.io/)

__Why we use it:__ Jasmine is fast, and has no third party dependencies. This means there is less varience between stack implementations when compared to a framework like Mocha which could utilize any assertion library. The increased predictability of a static assertion library without compromise to performance or functionality made Jasmine more stable in our eyes.

### Karma
__What it does:__ Karma is a test runner used for unit testing. Created by the Angular team it is "essentially a tool which spawns a web server that executes source code against test code for each of the browsers connected. The results of each test against each browser are examined and displayed via the command line to the developer such that they can see which browsers and tests passed or failed." -[Karma](https://karma-runner.github.io/1.0/intro/how-it-works.html)

__Why we use it:__ Karma was developed by the Angular team specifically for Angular unit testing. Karma also seamelessly integrates with the Jasmine testing framework. Since both Karma and Protractor use Jasmine this lets us test the whole stack with a single framework, making the developer's  workflow more consistent.

### Protractor

__What it does:__ "Protractor is an end-to-end test framework for AngularJS applications. Protractor runs tests against your application running in a real browser, interacting with it as a user would." -[Protractor](http://www.protractortest.org/#/)

__Why we use it:__ We chose Protractor for E2E testing because it allows the developer to test Angular-specific elements in an efficient manner out of the box. Less set-up work and more concise code means more concentration on developing and testing what matters, and less time wasted on tedious boilerplate code. On a side note both Protractor and Karma use Jasmine this lets us test the whole stack with a single framework, making the developer's  workflow more consistent.

<!-- image references -->
[Redux]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/logo-redux.png?raw=true 
[Immutable]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/Immutable-logo.png?raw=true 
[SocketIO]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/SOCKETIOICON.png?raw=true
[Mongoose]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/mongoose.png?raw=true
[Passport]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/passport.png?raw=true
[Protractor]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/protractor-logo.png?raw=true
[Jasmine]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/jasmine.png?raw=true
[Karma]: https://github.com/JCThomas4214/Documentation/blob/master/GOAT/assets/karma.png?raw=true