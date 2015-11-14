Este endpoint sirve para consultar por recorridos en transporte p&uacute;blico.

```
GET /2.0/consultar_gba?
```

Se debe realizar sobre el servidor: `https://recorridos.usig.buenosaires.gob.ar/`.

## Par&aacute;metros

| Nombre | Tipo | Descripci&oacute;n |
| ------ | ---- | ------------------ |
| `callback` | `String` | Nombre funcion jsonp a ser llamada |
| `tipo` | `Enum` | `transporte` para consultar por transporte p&uacute;blico |
| `gml` | `Bool` | `true` para que devuelva el `gml` del recorrido |
| `precargar` | `Int` | `3` |
| `opciones_caminata` | `Int` | Cuantos metros se esta dispuesto a caminar |
| `opciones_medios_colectivo` | `Bool` | Si se desea usar colectivos |
| `opciones_medios_subte` | `Bool` | Si se desea usar subte |
| `opciones_medios_tren` | `Bool` | Si se desea usar tren |
| `opciones_prioridad` | `Enum` | `avenidas` |
| `opciones_incluir_autopistas` | `Bool` | Si se deben incluir autopistas en los caminos |
| `opciones_cortes` | `Bool` | `true` |
| `max_results` | `Int` | |
| `trackVisits` | `Bool`| `false` |
| `origen` | `Par de coordenadas separadas por coma` | Origen desde donde se quiere viajar en sistema [tmerc](Conversion-de-coordenadas) |
| `origen_calles2` | ? | `0` |
| `origen_calles` | ? | `0` |
| `origen_calle_altura` | ? | `0` |
| `destino` | `Par de coordenadas separadas por coma` | Destino hasta donde se quiere viajar en sistema [tmerc](Conversion-de-coordenadas) | 
| `destino_calles2` | ? | `0` |
| `destino_calles` | ? | `0` |
| `destino_calle_altura` | ? | `0` |

## Respuesta

```
> https://recorridos.usig.buenosaires.gob.ar/2.0/consultar_gba?callback=jsonp_cb&tipo=transporte&gml=true&precargar=3&opciones_caminata=800&opciones_medios_colectivo=true&opciones_medios_subte=true&opciones_medios_tren=true&opciones_prioridad=avenidas&opciones_incluir_autopistas=true&opciones_cortes=true&max_results=10&trackVisits=false&origen=107204.51275668424%2C102278.59760261847&origen_calles2=0&origen_calles=0&origen_calle_altura=0&destino=106062.80468555214%2C104636.0048385304&destino_calles2=0&destino_calles=0&destino_calle_altura=0
```









