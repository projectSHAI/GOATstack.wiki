# Quick Overview of Client Side Testing

# Our Implementation of Client Side Testing

## Technologies used
* [Jasmine](https://jasmine.github.io/)
* [Karma]()
## Why we chose them

* Jasmine: We chose Jasmine as our testing framework due to its clear and obvious syntax. Also, the fact that it is 100% standalone made it a winner in our eyes. The minor loss in flexibility is far outweighed by the predictability and maintainability of a standalone package.
> On a side-note Jasmine also works flawlessly for E2E tests and server tests, so we're able to maintain the same testing standard throughout all our tests making development more consistent throughout all layers of the application.

* Karma: We chose Karma because it was made by Google for Angular 2. It's the most efficient test runner for Angular 2 client side testing.

# Client files which need testing:

* ### Actions:
 * #### Primary assumptions to test for:
  * is an action being called.
  * was the action that was called the correct one.
* ### Reducers:
 * #### Primary assumptions to test for:
  * Is the initial state correct
  * Is the previous state correct
  * Is the action correct
  * Is the next state correct

# Examples