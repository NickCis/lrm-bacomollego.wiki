Este endpoint sirve para obtener informaci&oacute;n de una parcela


```
GET /catastro/parcela/?
```

Se debe realizar sobre el servidor `https://epok.buenosaires.gob.ar/`

## Par&aacute;metros

| Nombre | Tipo | Descripci&oacute;n |
| ------ | ---- | ------------------ |
| `callback` | `String` | nombre de callback para `jsonp` |
| `codigo_calle` | `Number` | El c&oacute;digo que identifica a la calle |
| `altura` | `Number` | La altura |

## Respuesta

```
> https://epok.buenosaires.gob.ar/catastro/parcela/?callback=jsonp_cb&codigo_calle=19046&altura=2431

jsonp_cb({
  "unidades_funcionales":"-",
  "superficie_total":"3422.00",
  "frente":"62.10",
  "fondo":"55.11",
  "fuente":"AGIP (2008)",
  "pisos_sobre_rasante":"5",
  "srid":4326,
  "seccion":"09",
  "parcela":"021A",
  "centroide":[
    -58.400874248635283,
    -34.609429288050265
  ],
  "propiedad_horizontal":"No",
  "superficie_cubierta":"12214.00",
  "smp":"09-025-021A",
  "locales":"10",
  "cantidad_puertas":32,
  "vuc":"0.42",
  "smp_anterior":"09-025-020",
  "pisos_bajo_rasante":"1",
  "manzana":"025",
  "direccion":"AZCUENAGA 2",
  "smp_siguiente":"09-025-027",
  "puertas":[
    {
      "fuente":"catastro_juridico",
      "puerta_principal":true,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":2
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":8
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":10
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":12
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":16
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":18
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":22
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":24
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":26
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":30
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"",
      "altura":32
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"",
      "altura":34
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":36
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":40
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":42
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":44
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"AZCUENAGA",
      "fecha_actualizacion":"17/08/2012",
      "altura":48
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2401
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2411
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2415
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2419
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2421
    },
    {
      "fuente":"catastro_juridico",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2425
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2429
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"",
      "altura":2431
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"",
      "altura":2433
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"",
      "altura":2435
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2437
    },
    {
      "fuente":"catastro_juridico",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2441
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2443
    },
    {
      "fuente":"frentesparcelas_15072014",
      "puerta_principal":false,
      "puerta_oficial":true,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"17/08/2012",
      "altura":2449
    },
    {
      "fuente":"RUS 2008-2009",
      "puerta_principal":false,
      "puerta_oficial":false,
      "calle":"RIVADAVIA AV.",
      "fecha_actualizacion":"23/08/2010",
      "altura":2413
    }
  ],
  "pdamatriz":"206638"
})
```
