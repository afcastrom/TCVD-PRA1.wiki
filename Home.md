Página de scraping https://www.autoscout24.es/

Punto 1

Existen muchas Webs de compra/venta de vehículos; se ha elegido esta porque es una de las que acepta Web scraping. En su fichero robots.txt (anexado) se indica :

`Allow: /home/index/offer.asp`

Google nos dice que este site tiene mas de 6.6 millones de links.


Punto 2

Título Dataset: Precios de venta de coches de un modelo/versión concreta

Punto 3

Listado de vehículos a partir de parámetros de entrada: marca/modelo/versión.

Punto 4 

Esquema ....

Punto 5

Tabla con los siguientes campos : 
(la idea es extraer todos los pcon scrip osibles ... )

 * Fecha extracción datos
 * Precio: PVP de vehículo al contado
 * Año: Año/mes de la matriculación
 * Marca: Fabricante del vehículo
 * modelo: Modelo 
 * Versión: Versión detallada del vehículo
 * Combustible: Gasolina, diésel, eléctrico 
 * Kilómetros: Kilómetros recorridos
 * Tipo vendedor: Particular o privado
 * Origen: Lugar donde se encuentra el vehículo
 * Tipo estado vehículo: Ocasión, seminuevo, clasico, Demostración   
 * Link directo a anuncio.   

Periodo de extracción de datos semanal ...?

Método de extracción con script de Python y almacenamiento local en ficheros csv.

Punto 6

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


Punto 7

Nos permite ver cuántos vehículos y en qué rango de precios se mueven los semejantes al nuestro. 

Esto nos permitirá saber en que rango de precios de venta se encuentra nuestro vehículo


