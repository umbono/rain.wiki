_**This is an activity page of RAIN Language where I will be updating my notes and progress.**_

I started the development of RAIN on 05/17/2017. Initial code was committed on the same day (05/17/2017). Current project folder structure:

`RAIN`

 `|--config (directory)`

    `|--log4js.json`

 `|--docs (currently empty)`

 `|--lib`

    `|--log4j.js`

 `|--log`

    `|--rain.log`

    `|--error.log`

 `|--node_modules(All node modules installed via npm install)`

 `|--nodejs(Nodejs platform folder)`

 `|--scripts`

    `|-- test.js(random code)`

 `|--rain.properties
***

**05/24/2017**
1. Created log4js library to include a functionality to add a custom location of logs folder in a properties file.
The location within the log4js.json file will be updated by the value that user provided within the log4j.properties
file. 
2. Modified the package.json (root/file) with module-alias so that the user don`t have to add '../../../'.
3. Created a mod.js library and added all requires statement within this file. 
4. Importing this file is mandatory in any script as it loads all the custom modules.
5. First section and variable where user will be able to input the log location has been added to the properties file.
6. File validation and passing this log folder value to the logger library will be handled by the log4j.js library.

**05/27/2017**
1. Remove PyClass modules from the code. I decided to make the rain the most simplest and coolest.
2. Added constant class.
3. Removed properties folder and log4j.properties file. Added rain.properties as a main project properties file.