# Tools need for running Angular 2.0 Development
* [Node.js](https://nodejs.org/en/download/current/) 
* [Visual Studio Code (optional)](https://code.visualstudio.com/download)
# Commands 
	1. Cmd -> npm install -g typescript          ----- install typescript globally in local machine
	2. N1. g new <ProjectName>                        ----- to create angular project with necessary files  
	3. Ng start                                                   ----  to start application
	4. Package.json -> scripts ->                     ---- used to run concurrent of 2 command, run in typescript in watch mode and start lite webserver.
	"start": "concurrent \"npm run tsc:w\" \"npm run lite\" ",
	5. App.component.js.map        -- file used to debug java script file, it will take us to corresponding line in typescript.
	6. npm install -- download all packages which are included in package.json file
	7. npm start    --- To run/execute application and launch browser with application.
	8. Gulp or grunt are used to include typescript compilation as part of build process, these are called build automation tool.
	9. Directive - A class that allow us to extend or control DOM. We can create custom tags those are not part of standard html.
	10. Interpolation -- If the value of property is changed automatically reflect in view, this is called one-way binding.
Two-Way binding - is used in forms, if user updated input field from browser then property will be updated automatically in component.
