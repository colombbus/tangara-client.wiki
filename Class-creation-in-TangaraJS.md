## Simple class creation

  * Simple class `TSimplex.js` including `jQuery`: function without and with parameter :
    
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
    
qsdf