## Simple class creation main application
###  Simple class `TSimplex.js` 
A simple class can be created like this. 

Notice that the `index` scope is TSimplex; 

<pre>
define(['jquery'], function($) {
    function TSimplex() {
        var index = 3; 
        
        this.monolog = function() {
            console.log("I speak alone");
        };
        
        this.speak = function(sentence) {
            console.log("I say: " + sentence);
        };
        return TSimplex;
    }
});
</pre>

###  Complex class `TComplex.js`
A more complicated class can be created like [TEnvironment.js](https://github.com/colombbus/tangarajs/blob/master/js/tangara/TEnvironment.js) to be singleton.

<pre>
define(['jquery'], function($) {
    function TSingleton() {
        
        [...]
###  TObject creation
To create a TObject `TOxample`:
  - Create a directory `toxample` in 
        var singletonInstance = new TSingleton();

        return TSingleton;
    }
});
</pre>
Singleton classes in TangaraJS :
  * [TParser.js](https://github.com/colombbus/tangarajs/blob/master/js/tangara/TParser.js)
  * [TLink.js](https://github.com/colombbus/tangarajs/blob/master/js/tangara/TLink.js)
  * [TEnvironment.js](https://github.com/colombbus/tangarajs/blob/master/js/tangara/TEnvironment.js)
  * [TRuntime.js](https://github.com/colombbus/tangarajs/blob/master/js/tangara/TRuntime.js)
  * [TUI.js](https://github.com/colombbus/tangarajs/blob/master/js/tangara/TUI.js)
  * [TUtils.js](https://github.com/colombbus/tangarajs/blob/master/js/tangara/TUtils.js)

###  TObject creation
To create a TObject `TOxample`:
  - Create a directories 
  * `tangara/objects/toxample`
  * `tangara/objects/toxample/resources/`
  - Add to files 
  * `tangara/objects/resources/i18n.json`
  * `tangara/objects/resources/messages.json`
  - Add a block to `tangara/objects/objects.json`
<pre>
    ,
    "Text": {
        "path": "text",
        "translations": {
            "fr": "Texte",
            "es": "TBT",
            "en": "Text"
        }
    }
</pre>