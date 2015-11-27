##Welcome to the n-odata-server wiki!
Here you find detail information about the project as well as developer information.

### Release Notes
Read what has changed in the last releases. This link leads to the page that shows you all releases and
their notes.
[Release Notes](Release Notes)


### Developer information
Read this if you want to contribute to the project or if you want to fork it and do some further development in
your forked repository
#### Clone it from Github
To clone this project enter
`git clone https://github.com/htammen/n-odata-server.git n-odata-server`
This will clone the repository to your local folder `n-odata-server`
#### We use Typescript
We use [Typescript](http://www.typescriptlang.org/) for developing the application.
#### Transpile ts to js
To transpile the typescript files to javascript files you can either use the functionality of you IDE / Editor or
you can start `grunt` at the command line. If you want to use an IDE / Editor IntelliJ/IDEA, Microsoft Visual Studio,
Microsoft Visual Code and others should support Typescript very well.
The grunt script watches all your .ts files and transpiles them to a .js file on the fly on every change. 
