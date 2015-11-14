Con la ayuda de google encontre una *especificaci&oacute;n* de la API que *ofrece* USIG.

# [Web Services USIG](http://ws.usig.buenosaires.gob.ar/)

* [Web Services SOAP v1.0](http://ws.usig.buenosaires.gob.ar/1.0)
* [Web Services SOAP v1.1 (WS-I Compliant)](http://ws.usig.buenosaires.gob.ar/1.1)
* [Web Services REST](http://ws.usig.buenosaires.gob.ar/rest)
* [Servicio de Geocodificación REST v2.2](http://ws.usig.buenosaires.gob.ar/geocoder/2.2)
* [Servicio de consulta de datos útiles](http://ws.usig.buenosaires.gob.ar/datos_utiles)

## Web Services REST - USIG - Servicios REST v1.1

Url base: `http://ws.usig.buenosaires.gob.ar/rest`

```		
/convertir_coordenadas/

	Este método permite traducir coordenadas entre los sistemas GKBA, WGS84 Lon/Lat y WGS84 grados, minutos, segundos.
	Los parámetros son (x, y) y el formato de salida, que se indica con 'gkba', 'lonlat' y 'degrees' respectivamente.
	El formato de entrada se detecta automáticamente:
		
		Float x Coordenada x
		Float y Coordenada y
		String output Formato al que se quieren convertir las coordenadas
		
	Ejemplo:
	
	/convertir_coordenadas?x=100000&y=100000&output=lonlat
	
	devuelve:
	
	{"tipo_resultado":"Ok","resultado":{"x":"-58.463300","y":"-34.629269"}}
		
/normalizar_direcciones/

	Este método permite normalizar direcciones tanto en el formato 'calle altura' como en el formato 'calle y calle':
		
		String calle Nombre de la calle o intersección (i.e. Callao y Corrientes)
		String altura Altura de la calle o vacío en caso de intersección 
		Boolean desambiguar Desambiguar automáticamente (1) o no (0) cuando el nombre de la calle sea una 
				permutación del nombre oficial de la calle
		
	Ejemplos:
	
	/normalizar_direcciones?calle=sarmiento&altura=500&desambiguar=1
	
	devuelve:
	
	{"TipoResultado":"DireccionNormalizada",
		"DireccionesCalleAltura":{
			"direcciones":[{"CodigoCalle":"20074","Calle":"SARMIENTO","Altura":500}]
		},
		"DireccionesCalleCalle":{
			"direcciones":[]
		}
	}
		
	.....................................................................................................................
	
	/normalizar_direcciones?calle=sarmiento&altura=500&desambiguar=0
	
	devuelve:

	{"TipoResultado":"Ambiguedad",
		"DireccionesCalleAltura":{
			"direcciones":[
				{"CodigoCalle":"6049","Calle":"FRAGATA Pres. SARMIENTO","Altura":500},
				{"CodigoCalle":"20074","Calle":"SARMIENTO","Altura":500}]
		},
		"DireccionesCalleCalle":{
			"direcciones":[]
		}
	}	
		
	.....................................................................................................................
			
	/normalizar_direcciones?calle=sarmiento y callao&altura=&desambiguar=0
	
	devuelve:
		
	{"TipoResultado":"DireccionNormalizada",
		"DireccionesCalleAltura":{
			"direcciones":[]
		},
		"DireccionesCalleCalle":{
			"direcciones":[{"CodigoCalle1":"20074","Calle1":"SARMIENTO","CodigoCalle2":"3030","Calle2":"CALLAO AV."}]
		}
	}		
		
	.....................................................................................................................
		
	/normalizar_direcciones?calle=sarmiento&altura=5000&desambiguar=0
	
	devuelve:

	{"TipoResultado":"ErrorCalleInexistenteAEsaAltura"}		

/normalizar_y_geocodificar_direcciones/

	Este método permite normalizar direcciones tanto en el formato 'calle altura' como en el formato 'calle y calle' y
	geocodificarlas en un solo paso (en caso de que la normalización sea exitosa):
		
		String calle Nombre de la calle o intersección (i.e. Callao y Corrientes)
		String altura Altura de la calle o vacío en caso de intersección 
		Boolean desambiguar Desambiguar automáticamente (1) o no (0) cuando el nombre de la calle sea una 
				permutación del nombre oficial de la calle
		
	Ejemplos:
	
	/normalizar_y_geocodificar_direcciones?calle=sarmiento&altura=500&desambiguar=1
	
	devuelve:
	
	{
	  "Normalizacion":{
		"TipoResultado":"DireccionNormalizada",
		"DireccionesCalleAltura":{
			"direcciones":[{"CodigoCalle":"20074","Calle":"SARMIENTO","Altura":500}]
		},
		"DireccionesCalleCalle":{
			"direcciones":[]
		}
	  },
	  "GeoCodificacion":{
		"x":"108227.805241839","y":"102742.071302827"
	  }
	}		
```

## Servicio de Geocodificación REST v2.2 - USIG - GeoCoder v2.2

Url Base: `http://ws.usig.buenosaires.gob.ar/geocoder/2.2`

```		
/geocoding/

	Para geocodificar por calle y altura:

		Integer cod_calle Código de la calle
		Integer altura Altura válida correspondiente a dicha calle
		
		o 
		
		String cod_calle Nombre oficial de la calle
		Integer altura Altura válida correspondiente a dicha calle
	
	Para geocodificar por calle y calle:
	
		Integer cod_calle1 Código de la primera calle
		Integer cod_calle2 Código de la segunda calle
		
		o 
		
		String cod_calle1 Nombre oficial de la primera calle
		String cod_calle2 Nombre oficial de la segunda calle

	Para especificar el método de geocodificación puede agregarse un parámetro extra (opcional):
		
		String metodo Nombre del método de geocodificación a utilizar. Por defecto: 'puertas'. 
				  
	Métodos disponibles:
		 
		interpolacion:	Es el método estándar de geocodificación que utiliza sólo la información disponible
				en el callejero. La ubicación del punto en el segmento se calcula interpolando la altura
				en proporción a la longitud del tramo y su rango de alturas total.
						 
		puertas: 	Utiliza información de puertas oficiales para ubicar el punto con la máxima precisión posible
				para direcciones correspondientes a puertas oficiales y mejorar la geocodificación de direcciones
				que no corresponden a puertas oficiales mediante la interpolación entre puertas existentes.
		 
		centroide:	Este método sólo tiene sentido para geocodificar puertas oficiales. La geocodificación devuelta
				consiste en el centroide de la parcela asociada a la puerta oficial indicada.
				
	Ejemplos:
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/geocoding?cod_calle=3001&altura=5790
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/geocoding?cod_calle=CABILDO AV.&altura=1234
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/geocoding?cod_calle=CABILDO%20AV.&altura=1234&metodo=centroide
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/geocoding?cod_calle1=3030&cod_calle2=20057
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/geocoding?cod_calle1=callao av.&cod_calle2=santa fe av.

/reversegeocoding/

	Para realizar una geocodificación inversa en coordenadas GKBA o WGS84 (formatos 'grados, minutos, segundos' o 'Lat, Long' floats):
		
		String x Coordenada x
		String y Coordenada y
		
	Ejemplos:
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/reversegeocoding?x=100000&y=100000
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/reversegeocoding?x=-58.42&y=-34.61
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/reversegeocoding?x=58d24'41.301"W&y=34d35'40.701"S

/smp/

	Para obtener el SMP dado un código de calle y una altura:
		
		Integer cod_calle Código de la calle
		Integer altura Altura válida correspondiente a dicha calle
	
	Ejemplo:
		http://ws.usig.buenosaires.gob.ar/geocoder/2.2/smp?cod_calle=3001&altura=5790
```		

## Servicio de consulta de datos útiles - USIG - Datos Útiles

Url base: `http://ws.usig.buenosaires.gob.ar/datos_utiles`
```
USIG - Datos Útiles

Consulta de Barrio, Comuna, Comisaría, Área Hospitalaria, Región Sanitaria y Distrito Escolar para un lugar determinado.

Parámetros:
	
	Float x Coordenada x del lugar a consultar
	Float y Coordenada y del lugar a consultar
	
	o bien:
	
	String calle Nombre de la calle o intersección de calles
	Integer altura Altura de la calle correspondiente a la dirección o vacío en caso de intersección
```