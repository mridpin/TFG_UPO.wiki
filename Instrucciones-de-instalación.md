## Requerimientos
1. Tener un JDK de Java instalado. [Para Windows y MacOS puede obtenerse aquí](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 
2. El navegador debe tener JavaScript habilitado (viene habilitado por defecto)

***

## Pasos a seguir
1. [Descargar ](https://mega.nz/#!0JtzAZaI!a6dwaxrAJ3gFZ47zqHv_7tcTn3G9ay15asTYqyjv4yE) y descomprimir el zip, dejando el fichero jar y las dos carpetas en la misma ubicación. Se incluyen imágenes y ficheros de ejemplo para el uso de la aplicación.
2. Abrir el terminal ("Powershell" o "cmd" en Windows o "Terminal" en Mac) y desplazarse a la ubicación del fichero jar mediante el comando "cd". Si colocamos la carpeta app en el escritorio (recomendado por sencillez):
`cd Desktop\APP`

3. Ejecutar el fichero jar mediante el siguiente comando en el terminal:
`java -jar rol-0.0.1-SNAPSHOT.jar`

4. Podemos abrir la base de datos desde el navegador mediante el enlace localhost:8080/h2, e introducir las credenciales por defecto. Podemos consultar los datos creados realizando consultas SELECT * FROM table y seleccionando "Run". Las consultas se crear automáticamente al hacer clic en una tabla.
![instrucciones](https://i.imgur.com/NfTaBCa.png)
![consultas](https://i.imgur.com/a3AToIN.png)
5. Para abrir la aplicacion, simplemente navegamos a localhost:8080 en el navegador

6. Para cerrar la aplicación, presionar Ctrl+C en el terminal.

La base de datos es "in memory", por lo que los datos se perderán al cerrar la aplicación. Esto será así solo durante el desarrollo
