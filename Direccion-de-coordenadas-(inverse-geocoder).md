Este endpoint sirve para obtener el nombre de una calle apartir de sus coordenadas. Se utilizan coordenadas de Latitud y Longitud.

```
GET /geocoder/2.2/reversegeocoding/?
```

Se debe realizar sobre el servidor `https://ws.usig.buenosaires.gob.ar/`

## Par&aacute;metros

| Nombre | Tipo | Descripci&oacute;n |
| ------ | ---- | ------------------ |
| `callback` | `String` | Nombre de callback `jsonp` |
| `x` | `Number` | Longitud |
| `y` | `Number` | Latitud |

## Respuesta

```
> https://ws.usig.buenosaires.gob.ar/geocoder/2.2/reversegeocoding/?callback=jsonp_cb&x=-58.40035915374756&y=-34.60979779667678
jsonp_cb({
  "parcela":"20-034-009H",
  "puerta":"RIVADAVIA AV. 2396",
  "puerta_x":"105777.671226",
  "puerta_y":"102152.39598",
  "calle_alturas":"RIVADAVIA AV. 2301-2400",
  "esquina":"RIVADAVIA AV. y AZCUENAGA",
  "metros_a_esquina":"10.4",
  "altura_par":"RIVADAVIA AV. 2392",
  "altura_impar":"RIVADAVIA AV. 2391"
})
```