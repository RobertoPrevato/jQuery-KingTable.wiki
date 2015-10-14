The KingTable source code is organized this way:
* in [R.js](https://github.com/RobertoPrevato/R.js) modules;
* the core logic is contained in the file kingtable-core.js, which depends mainly on [Lodash](https://lodash.com/);
* the core logic is abstracted from DOM manipulation; therefore it needs to be coupled with something that takes care of DOM manipulation; I called this something "connector"; since it works as a bridge between the business logic and the DOM
* the default connector that I wrote is using jQuery and Lodash (jquery.kingtable.lodash.js)
* it is possible to write other kind of "connectors", for example to utilize [Knockout](http://knockoutjs.com/) to build the DOM

I wrote the code independent from opinionated libraries, like Angular, Backbone and Knockout, and this is _intentional_. The first version I wrote dependend upon Backbone, and I regretted this. When I write code, I want it to be as reusable as possible, and depending upon those libraries that bring ideological concerns, is an enemy of reusability.