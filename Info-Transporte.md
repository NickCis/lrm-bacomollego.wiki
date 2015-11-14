Este endpoint sirve para obtener informaci&oacute;n del transporte de una posici&oacute;n.

Recibe como par&aacute;metros las coordenadas en [`tmerc`](Conversion-de-coordenadas).

```
GET 2.0/info_transporte/?
```

Se debe realizar sobre el servidor `https://recorridos.usig.buenosaires.gob.ar/`

## Par&aacute;metros

| Nombre | Tipo | Descripci&oacute;n |
| ------ | ---- | ------------------ |
| `callback` | `String` | nombre de callback para `jsonp` |
| `x` | `Number` | Posici&oacute;n x |
| `y` | `Number` | Posici&oacute;n y |

## Respuesta

```
> https://recorridos.usig.buenosaires.gob.ar/2.0/info_transporte/?callback=jsonp_cb&x=105728.97042615821&y=102163.1409316005&_=1447470636764
jsonp_cb({
  "info":{
    "bus":[
      "2",
      "5",
      "7",
      "8",
      "19",
      "32",
      "41",
      "56",
      "61",
      "62",
      "64",
      "68",
      "71",
      "75",
      "86",
      "88",
      "90",
      "95",
      "98",
      "101",
      "103",
      "104",
      "105",
      "115",
      "118",
      "129",
      "132",
      "146",
      "151",
      "165",
      "168",
      "188",
      "194"
    ],
    "train":[

    ],
    "subway":[
      "ALBERTI (L\u00ednea A)",
      "PASCO (L\u00ednea A)",
      "PLAZA ONCE (L\u00ednea H)"
    ],
    "fuente":{
      "fechaActualizacion":"Diciembre 2007",
      "proveedor":"Informacion brindada por: Secretaria de Transporte de la Nacion - Ministerio de Planificacion Federal, Inversion Publica y Servicios"
    }
  }
})
```


