## Simple class creation

    define(['jquery'], function($) {
        function TRegis() {
            var index = 3; 
    
            this.parler = function(phrase) {
                console.log("Je dis : " + phrase );
            };
    	      return TRegis;
            }
    });

dfq