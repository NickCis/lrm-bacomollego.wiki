
En las paginas de la wiki se encuentra como utilizar la api de la pagina [Como Llego](https://mapa.buenosaires.gob.ar/comollego/).

Esta api no es oficial, asi que, podria dejar de andar en cualquier momento.


## JsonP

Los request de la api se realizan mediante `JSONP`. Una implementaci&oacute;n muy sencilla para utilizarla en el navegador podr&iacute;a ser la siguiente:

```
!function(){
  var counter = 0;
  window.JsonP = function JsonP(url, cb){
    var cbName = "cb_"+(counter++);
    window[cbName] = cb 
    var script = document.createElement("script");
    script.src = url+"&callback="+cbName;
    document.body.appendChild(script);
  }
}()
```
