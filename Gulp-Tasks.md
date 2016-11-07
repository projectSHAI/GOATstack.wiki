The GOAT-stack uses gulp to organize complex tasks that involves building the application for different environments. Upon looking inside the gulpfile.js you'll notice that no tasks are present? We decided that if we were obligated to use typescript on the client side, then we might as well develop with it in every aspect of the stack. Unfortunately gulp does not search for a gulpfile.ts and precompile but rather a gulpfile.js and execute. **The real gulpfile (where all the tasks are) is located in the `config/gulp/gulpclass.ts` file**. We decided that using typescript would be benifitial for developers because of the es6 capabilities that are part of the superset (most notable: _string interpolation_).

**Note**: _there are a lot more tasks than discussed below, you will observe this each task's flowchart_

## Lets see some tasks already

#### `gulp`

#### `gulp prod`

#### `gulp build:prod`

#### `gulp test`

#### `gulp test:e2e`



