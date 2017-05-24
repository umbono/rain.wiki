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

 `|--properties`

    `|--log4j.properties`

 `|--scripts`

    `|-- test.js(random code)`

 `|--src`

    `|--com`

       `|--rain`

          `|--master`

             `|-utils`

***

**05/24/2017**
1. Created log4js library to include a functionality to add a custom location of logs folder in a properties file.
The location within the log4js.json file will be updated by the value that user provided within the log4j.properties
file. 