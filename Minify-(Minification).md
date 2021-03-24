_Topic #3 - Minify assets that get send to the client_  
_Set-up a small build chain that minifies code that get sends to the client._   
_For example you can use UglifyJS or CSSNano to minify JavaScript or CSS._ - Sofya

### **Wat is Minification?**  
Minification is een manier waarbij code en opmaak in webpagina's en scriptbestanden worden geminimaliseerd (reducing size).   
Het is een methode die wordt gebruikt om de laadtijd te beperken.  
Minificatie zorgt voot een drastische verbetering van de snelheid van de website en de toegankelijkheid hiervan,  
wat direct linkt naar een betere gebruikerservaring.

### **Waarom is Minification handig?**  
Tijdens het coderen gebruik je veel whitespaces, geef je comments aan of code helder te maken voor jezelf maar ook voor iemand anders die jou code doorleest. De browser heeft deze punten niet nodig om de code te kunnen begrijpen, en is dus voor de client-side eigenlijk onrelevant. Ze kunnen alleen maar extra netwerkverkeer veroorzaken zonder enig functioneel voordeel op te leveren aan de output.


***


### **UglifyJS**  
Met de UglifyJS module kunnen we .js bestanden minimaliseren en deze minimalisatie in een andere file ophalen. Zo houden we de originele code zoals die was en kunnen de nieuwe bestanden gebruikt worden als we de website live zetten.

- Hoe gebruik je uglylifyJs module in nodejs?
```
//get a reference to the uglify-js module
var UglifyJS = require('uglify-js');
 
//get a reference to the minified version of file-1.js
var result = UglifyJS.minify("file-1.js");
 
//view the output
console.log(result.code);
```  
In het voorbeeld hierboven wordt in de tweede regel:  
`var result = UglifyJS.minify("file-1.js");`  
`file-1.js` wordt hier ge-minifyd.
Het enige wat nog mist is code die de geminifyde versie in een nieuw bestand zet, zodat we beiden versies in ons bezit hebben.

***


### **cssNano** 
Cssnano is een minifier waarmee we specifiek .css bestanden kunnen minimaliseren, cssnano wordt samen gebruikt met PostCSS package waarin je dus files makkelijk en snel kunt transformeren, in dit geval dus een compacte size.

`npm install cssnano --save-dev`  
`npm install postcss-cli --global`    
Daarna gaan we cssnano configureren door een `postcss.config.js` bestand aan te maken en daarin stop je alle gebruikte plugins van je project:
```
module.exports = {
    plugins: [
        require('cssnano')({
            preset: 'default',
        }),
    ],
};
```
`postcss input.css > output.css`  
Dit gebeurt in de command line, er wordt dus van de input.css file een nieuwe file gemaakt output.css waarin de minified css instaat.



_Bronnen_  
[Minification](https://www.imperva.com/learn/performance/minification/)  
[UglifyJs with node](https://blog.kevinchisholm.com/javascript/node-js/getting-started-with-the-uglify-js-node-js-module/)  
[cssnano](https://cssnano.co/docs/Introduction/)  
[postcss](https://www.toptal.com/front-end/postcss-sass-new-play-date)


