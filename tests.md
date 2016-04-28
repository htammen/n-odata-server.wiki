# Testing
**_This document is in progress_**
  
For automtically testing our application we decided to use some commonly used tools by node.js developers. If you write tests for the n-odata-server we encourage you to use these tools.  
Those are:

* [mocha](https://mochajs.org/) as test framework. You have to **install it globally**
* [chai](http://chaijs.com/) as assertion library. It is installed locally by the project

## Writing tests
For writing tests just have a look into the `test` folder and see how we did our other tests.  
If you have a better idea just discuss it with us in our Slack. 

## Running tests
To run the tests you simply execute  
```
npm test
```  
on the command line.

If you want to get the code coverage evaluated by istanbul you have to run  
```
npm test --coverage
```
or
```
npm run coverage
```
The coverage data is saved in folder `./coverage`. A html report of the coverage is saved in file `./coverage/lcov-report/index.html`.

## Debugging tests
To debug your tests in Chrome do the following.  
Open a terminal and enter  
```
node-inspector
```
(must have been installed, see link below for more details)  
Open another terminal and enter
```
mocha --debug-brk test/**
```
Open Chrome an go to the URL  
`http://127.0.0.1:8080/?ws=127.0.0.1:8080&port=5858`

After a few seconds the debugger should stop at the first line of code.


## Useful links
Here are some useful links to get familiar with testing in detail.  

* [Promises in Javascript unit tests](http://www.sitepoint.com/promises-in-javascript-unit-tests-the-definitive-guide/)
* [How to debug mocha test with Chrome](http://blog.andrewray.me/how-to-debug-mocha-tests-with-chrome/)
* [Unit testing, the Clock way](http://www.clock.co.uk/blog/tools-for-unit-testing-and-quality-assurance-in-node-js) 
* [npm code coverage in 2 steps](http://www.clock.co.uk/blog/npm-module-code-coverage-in-2-simple-steps)
* [JavaScript Code Coverage with Istanbul](http://ariya.ofilabs.com/2012/12/javascript-code-coverage-with-istanbul.html)
* [Video that shows usage of istanbul](https://egghead.io/lessons/javascript-how-to-write-a-javascript-library-adding-code-coverage-recording-with-istanbul) 