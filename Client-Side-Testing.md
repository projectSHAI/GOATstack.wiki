# Quick Overview of Client Side Testing

# Our Implementation of Client Side Testing

## Technologies used
* [Jasmine](https://jasmine.github.io/)
* [Karma](https://karma-runner.github.io/1.0/index.html)
## Why we chose them

* Jasmine: We chose Jasmine as our testing framework due to its simple syntax, and the fact that it is 100% standalone. 
> On a side-note Jasmine is a requirement to test the Angular2 framework because of the lack of hook libraries for other testing frameworks. Instead of adhearing to a differrnt testing framework for the server-side we believed it would be simpler to use Jasmine for all layers of the GOAT-stack.

* Karma: We chose Karma because it was made by Google and chosen by Google as a test-runner for Angular 2.

### Because of our implementation of Redux for Angular2 only two files are responsible for client-side data handling, 'actions' and 'reducers'. Components should only be responsible for DOM event manipulation and/or hooks for the Redux store data to their respective templates. Which means Protractors e2e testing should be responsible for the rest.

* Actions:
  * Primary assumptions to test for:
    * is an action being called.
    * was the action that was called the correct one.
* Reducers:
  * Primary assumptions to test for:
    * Is the initial state correct
    * Is the previous state correct
    * Is the action correct
    * Is the next state correct

# Examples

## Action

