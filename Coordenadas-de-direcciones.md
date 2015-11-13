Este enpoint sirve para resolver las coordenadas de una direcci&oacute;n espec&iacute;fica.

```
GET /geocoder/2.2/geocoding/?
```

Se debe realizar sobre el servidor ```https://ws.usig.buenosaires.gob.ar/```.

## Par&aacute;metros

| Nombre | Tipo | Descripci&oacute;n |
| ------ | ---- | ------------------ |
| `callback` | `String` | Nombre de funcion `JSONP` |
| `cod_calle` | `Int` | C&oacute;digo de calle, el `cod_calle` que se obtiene al [Normalizar Nombres](Normalizar-Nombres) |
| `altura` | `Int` | Altura de la calle |

## Respuesta

```
> https://ws.usig.buenosaires.gob.ar/geocoder/2.2/geocoding/?callback=jsonp_cb&cod_calle=19046&altura=1300
jsonp_cb({
  "x":107204.512759,
  "y":102278.600577
})
```

Tener en cuenta que las coordenadas `x` e `y` estan en [`EPSG:97433`](Conversion-de-coordenadas).




