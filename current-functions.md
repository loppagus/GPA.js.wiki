

# list of current functions 

functions are listed by their general topics
* temperature
* distance
* weight

***

##temperature functions


###convert celsius to fahrenheit 

(c)elsius (t)o (f)ahrenheit

    function ctf(temp) {
     var out = temp * 1.800 + 32;
     return out;
     } 


(f)ahrenheit (t)o (c)elsius

     function ftc(temp) {
     var out = (temp-32)/ 1.800;
     return out;
     }

(k)elvin (t)o (c)elsius

     function ktc(temp){
     var out = (temp-273.15);
     return out;
     }

(k)elvin (t)o (c)elsius

     function ktf(temp){
     var out = (temp*(9/5))-459.67;
     return out;
     }

***
#distance functions

kilometers to miles: km t m 

     function kmtm(km){
     var out = km * 0.62137;
     return out;
     }