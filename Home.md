

## Punto 1

### Contexto

El integrante del equipo, Toni Castro, estaba interesado en vender su actual coche y se le ocurrió realizar web scraping a una página de compra/venta de coches,con el objetivo de captar los datos de vehículos similares y poder extraer información útil para su venta. 

Por este motivo, el fin de presente práctica, es generar un fichero, que contiene los datos de coches anunciados en una web de segundo mano, para aportar información a un posible vendedor,siendo el input, el modelo del coche que se desea vender.

Existen muchas Webs de compra/venta de vehículos; se ha elegido la página  https://www.autoscout24.es/, porque permite Web scraping. 

En su fichero robots.txt (anexado) se indica :

`Allow: /home/index/offer.asp`

Cómo comentario, Google nos dice que este site tiene mas de 6.6 millones de links.


## Punto 2 

### Título Dataset

Características de venta de coches de un modelo/versión concreta

## Punto 3

### Descripcion del dataset

Listado de atributos de vehículos anunciados para su venta, a partir de parámetros de entrada: marca/modelo/versión.

## Punto 4 

### Esquema
El esquema se realizará en la entrega final de la práctica

## Punto 5

### Contenido

La idea es extraer todos los datos relevantes para una futura venta del vehículo 

Se generará un fichero .csv con los siguientes campos: 

* * * * * * * *  * **Fecha extracción datos**
* * * * * * * *  * **Precio**: PVP de vehículo al contado
* * * * * * * *  * **Año**: Año/mes de la matriculación
* * * * * * * *  * **Marca**: Fabricante del vehículo
* * * * * * * *  * **modelo**: Modelo 
* * * * * * * *  * Versión: Versión detallada del vehículo
* * * * * * * *  * Combustible: Gasolina, diésel, eléctrico 
* * * * * * * *  * **Kilómetros**: Kilómetros recorridos
* * * * * * * *  * Tipo vendedor: Particular o privado
* * * * * * * *  * Origen: Lugar donde se encuentra el vehículo
* * * * * * * *  * Tipo estado vehículo: Ocasión, seminuevo, clasico, Demostración   
* * * * * * * *  * Link directo a anuncio.   


Periocidad de extracción: semanal.

Método de extracción: Script de Python y almacenamiento local en ficheros csv.

## Punto 6

### Agradecimientos

La consulta 'whois' a esta web, no nos proporciona información.

`>>> print(whois.whois('https://www.autoscout24.es'))
{
  "emails": null,
  "state": null,
  "status": null,
  "country": null,
  "domain_name": null,
  "creation_date": null,
  "registrar": null,
  "dnssec": null,
  "updated_date": null,
  "name_servers": null,
  "expiration_date": null,
  "whois_server": null,
  "referral_url": null,
  "org": null,
  "address": null,
  "city": null,
  "zipcode": null,
  "name": null
}`


## Punto 7

### Inspiración

Nos permite tener información sobre vehículos semenjantes al nuestro y en qué rango de precios se mueven. 
Esto nos permitirá saber cuanta oferta de ese modelo hay, en que rango de precios de venta se encuentra, en que zona hay mas o menos oferta.


