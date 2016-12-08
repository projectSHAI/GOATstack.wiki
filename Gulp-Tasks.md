#Why Gulp?
It would have been nice to simply use npm run commands to build the stack but things are just too complicated for that. To organize the complexities better, GOAT-stack uses gulp to build the application for different environments.

#Our implementation with typescript
Upon looking inside the gulpfile.js you'll notice that no tasks are present. **The real gulpfile is located in the `config/gulp/gulpclass.ts` file**. We decided that using typescript would be beneficial for developers because of the es6 capabilities that are part of the super-set (most notable: _string interpolation_).

Check out the [gulpclass](https://github.com/pleerock/gulpclass) package to get a better syntactical understanding

Main tasks:
+ [gulp](#gulp)
+ [gulp prod](#gulp_prod) 
+ [gulp build:prod](#gulp_build_prod) 
+ [gulp test](#gulp_test) 
+ [gulp test:e2e](#gulp_test_e2e)
+ [gulp test:e2e:prod](#gulp_test_e2e_prod)
+ [gulp build:heroku](#gulp_build_heroku)
+ [gulp deploy:heroku](#gulp_deploy_heroku)

**Note**: _there are a lot more tasks than the ones you should use, you will observe this in each task's flowchart_

# Let's see some tasks already

<a name="gulp"></a>
### `gulp`: starts development environment on http://localhost:5000
1. **env_dev**-> change the process.env.NODE_ENV to development
2. **lint** -> lint all ts and scss files inside the project
  1. scsslint
  2. tslint
3. **mongod_start** -> start the mongo server as a child process
4. **build_clean** -> clean any js files from the dist and app folders
5. **build_project** -> builds the project for development into the dist folder
  1. replace_main_dev -> use gulp-replace to change the main.ts file for dev configuration
  2. build -> compiles ts files into dist
  3. build_sequence
    1. build_sass -> compile style.scss file into dist
    2. build_html -> use gulp-replace to inject default app information into index.html and move to dist
    3. build_assets -> compress and move jpg,png,and svg files to dist
    4. build_systemConf -> move development systemjs.config file to dist
6. **nodemon** -> start the node server
7. **watch** -> watch the ts, html, scss, config files for individual compilation when changed

<a name="gulp_prod"></a>
### `gulp prod`: start the production environment on http://localhost:8443

**Note**: _build_client_prod is very workaround because of @angular/compiler-cli issues. We plan on simplifying this when all issues are resolved_

1. **env_prod**-> change the process.env.NODE_ENV to production
2. **mongod_start** -> start the mongo server as a child process
3. **build_clean** -> clean any js files from the dist and app folders
4. **build_project_prod** -> build project into dist for production
  1. build_client_prod -> build the client then bundle (rollup) and compress
    1. replace_main_dev -> make sure main.ts starts in dev config
    2. replace_aot_pre -> make sure tsconfig-aot.json starts in first compile config
    3. compile_client_prod -> first compilation! js files into ngc-aot/tsc folder and ngfactory into app folder
    4. replace_main_prod -> change main.ts to production config
    5. replace_aot_fin -> change tsconfig-aot.json to final compilation config 
    6. compile_client_prod -> second compilation! js and ngfactory files into ngc-aot folder (not ngc-aot/tsc)
    7. rollup_client -> use rollup to tree shake and bundle the AoT client compilation
    8. build_clean_prod -> remove all js, ngfactory, shim files from app and delete ngc-aot folder
    9. replace_main_dev -> bring main.ts back to dev config
    10. replace_aot_pre -> bring tsconfig-aot.json back to first compile config
  2. build_sequence_prod
    1. build_sass -> compile style.scss file into dist
    2. build_html -> use gulp-replace to inject default app information into prod index.html and move to dist
    3. build_assets -> compress and move jpg,png,and svg files to dist
    4. build_index -> move the production systemjs.config files to dist (index.js & systemjs.server)
  3. build_server_prod -> compile/bundle the server into the tmp folder for compression
  4. compress_server -> compress the server bundle and move to dist
  5. compress_css -> uglify style.css in dist
  6. delete_tmp -> delete tmp folder
5. **nodemon_prod** -> start the node server (for production)

<a name="gulp_build_prod"></a>
### `gulp build:prod`: Build the production ready app without running
1. **build_clean** -> clean any js files from the dist and app folders
2. **build_project_prod** -> build project into dist for production
  1. build_client_prod -> build the client then bundle (rollup) and compress
    1. replace_main_dev -> make sure main.ts starts in dev config
    2. replace_aot_pre -> make sure tsconfig-aot.json starts in first compile config
    3. compile_client_prod -> first compilation! js files into ngc-aot/tsc folder and ngfactory into app folder
    4. replace_main_prod -> change main.ts to production config
    5. replace_aot_fin -> change tsconfig-aot.json to final compilation config 
    6. compile_client_prod -> second compilation! js and ngfactory files into ngc-aot folder (not ngc-aot/tsc)
    7. rollup_client -> use rollup to tree shake and bundle the AoT client compilation
    8. build_clean_prod -> remove all js, ngfactory, shim files from app and delete ngc-aot folder
    9. replace_main_dev -> bring main.ts back to dev config
    10. replace_aot_pre -> bring tsconfig-aot.json back to first compile config
  2. build_sequence_prod
    1. build_sass -> compile style.scss file into dist
    2. build_html -> use gulp-replace to inject default app information into prod index.html and move to dist
    3. build_assets -> compress and move jpg,png,and svg files to dist
    4. build_index -> move the production systemjs.config files to dist (index.js & systemjs.server)
  3. build_server_prod -> compile/bundle the server into the tmp folder for compression
  4. compress_server -> compress the server bundle and move to dist
  5. compress_css -> uglify style.css in dist
  6. delete_tmp -> delete tmp folder

<a name="gulp_test"></a>
### `gulp test`: Builds project and runs jasmine and karma for server/client-side testing
1. **env_test**-> change the process.env.NODE_ENV to test
2. **lint** -> lint all ts and scss files inside the project
  1. scsslint
  2. tslint
3. **mongod_start** -> start the mongo server as a child process
4. **build_clean** -> clean any js files from the dist and app folders
5. **build_project** -> builds the project for development into the dist folder
  1. replace_main_dev -> use gulp-replace to change the main.ts file for dev configuration
  2. build -> compiles ts files into dist
  3. build_sequence
    1. build_sass -> compile style.scss file into dist
    2. build_html -> use gulp-replace to inject default app information into index.html and move to dist
    3. build_assets -> compress and move jpg,png,and svg files to dist
    4. build_systemConf -> move development systemjs.config file to dist
6. **test_server** -> runs jasmine testing on server spec and integration files
7. **test_client** -> runs karma/jasmine testing on client component spec files
8. **exit** -> use to exit testing process

<a name="gulp_test_e2e"></a>
### `gulp test:e2e`: Builds the project and start protractor e2e tests
1. **env_test**-> change the process.env.NODE_ENV to test
2. **mongod_start** -> start the mongo server as a child process
3. **build_clean** -> clean any js files from the dist and app folders
4. **build_project** -> builds the project for development into the dist folder
  1. replace_main_dev -> use gulp-replace to change the main.ts file for dev configuration
  2. build -> compiles ts files into dist
  3. build_sequence
    1. build_sass -> compile style.scss file into dist
    2. build_html -> use gulp-replace to inject default app information into index.html and move to dist
    3. build_assets -> compress and move jpg,png,and svg files to dist
    4. build_systemConf -> move development systemjs.config file to dist
5. **protractor** -> updates the selenium webdriver, then starts protractor tests in app-e2e folder

<a name="gulp_test_e2e_prod"></a>
### `gulp test:e2e:prod`: Builds the project in production and starts protractor e2e tests
1. **env_test**-> change the process.env.NODE_ENV to test
2. **mongod_start** -> start the mongo server as a child process
3. **build_clean** -> clean any js files from the dist and app folders
4. **build_project_prod** -> build project into dist for production
  1. build_client_prod -> build the client then bundle (rollup) and compress
    1. replace_main_dev -> make sure main.ts starts in dev config
    2. replace_aot_pre -> make sure tsconfig-aot.json starts in first compile config
    3. compile_client_prod -> first compilation! js files into ngc-aot/tsc folder and ngfactory into app folder
    4. replace_main_prod -> change main.ts to production config
    5. replace_aot_fin -> change tsconfig-aot.json to final compilation config 
    6. compile_client_prod -> second compilation! js and ngfactory files into ngc-aot folder (not ngc-aot/tsc)
    7. rollup_client -> use rollup to tree shake and bundle the AoT client compilation
    8. build_clean_prod -> remove all js, ngfactory, shim files from app and delete ngc-aot folder
    9. replace_main_dev -> bring main.ts back to dev config
    10. replace_aot_pre -> bring tsconfig-aot.json back to first compile config
  2. build_sequence_prod
    1. build_sass -> compile style.scss file into dist
    2. build_html -> use gulp-replace to inject default app information into prod index.html and move to dist
    3. build_assets -> compress and move jpg,png,and svg files to dist
    4. build_index -> move the production systemjs.config files to dist (index.js & systemjs.server)
  3. build_server_prod -> compile/bundle the server into the tmp folder for compression
  4. compress_server -> compress the server bundle and move to dist
  5. compress_css -> uglify style.css in dist
  6. delete_tmp -> delete tmp folder
5. **protractor_prod** -> updates the selenium webdriver, then starts protractor tests in app-e2e folder

<a name="gulp_build_heroku"></a>
### `gulp build:heroku`: Builds the project in production configured for heroku deployment
1. **build_clean** -> clean any js files from the dist and app folders
2. **build_project_heroku** -> build project into dist for production
  1. build_client_prod -> build the client then bundle (rollup) and compress
    1. replace_main_dev -> make sure main.ts starts in dev config
    2. replace_aot_pre -> make sure tsconfig-aot.json starts in first compile config
    3. compile_client_prod -> first compilation! js files into ngc-aot/tsc folder and ngfactory into app folder
    4. replace_main_prod -> change main.ts to production config
    5. replace_aot_fin -> change tsconfig-aot.json to final compilation config 
    6. compile_client_prod -> second compilation! js and ngfactory files into ngc-aot folder (not ngc-aot/tsc)
    7. rollup_client -> use rollup to tree shake and bundle the AoT client compilation
    8. build_clean_prod -> remove all js, ngfactory, shim files from app and delete ngc-aot folder
    9. replace_main_dev -> bring main.ts back to dev config
    10. replace_aot_pre -> bring tsconfig-aot.json back to first compile config
  2. build_sequence_heroku
    1. build_sass -> compile style.scss file into dist
    2. build_html -> use gulp-replace to inject default app information into prod index.html and move to dist
    3. build_assets -> compress and move jpg,png,and svg files to dist
    4. build_index -> move the production systemjs.config files to dist (index.js & systemjs.server)
    5. build_package_heroku -> move and configure package.json for heroku to the dist folder
  3. build_server_heroku -> compile/bundle the server into the tmp folder with Heroku configuration for compression
  4. compress_server -> compress the server bundle and move to dist
  5. compress_css -> uglify style.css in dist
  6. delete_tmp -> delete tmp folder

<a name="gulp_deploy_heroku"></a>
### `gulp deploy:heroku`: Builds the project in production and deploys to heroku
1. **build_clean_heroku** -> clean .git folder from the dist
2. **heroku_prompt** -> prompts the user for heroku deployment actions (push to existing heroku app || create new heroku app)
  1. Will build:heroku after selection is made
  2. git init, add, commit, and pushes to heroku app repo