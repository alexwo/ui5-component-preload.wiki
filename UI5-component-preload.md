## To start:
if you don't have nodejs yet:

https://nodejs.org/en/download/

1. Clone/Download this project and run 
> npm install

1. Create a folder named widgets and add place your components inside it

1. Register your widgets or components inside openui5_preload section at the Gruntfile.js file:
 *  cwd - path to the component inside widgets folder, for instance widgets/myapp
 *  prefix - the namespace of the component
 *  dest - the location where the component preload will be placed, normally same location as component.js

To run build from command line, install:
> npm install grunt-cli -g 

Run build:
> grunt



