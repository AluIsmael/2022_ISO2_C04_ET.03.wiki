# Inicio
Primero mostraremos todos los resultados de JaCoCo, Surefire, CPD, PMD, FindBugs, CheckStyles aparte de la documentación de JavaDoc.

## Surfire Report
Hemos encontrado algunos errores a la hora de hacer la comprobación de la realización de los test, lo solucionaremos en la correspondiente Issue.
![Captura](https://user-images.githubusercontent.com/55651737/209404710-8987de1c-34e8-4cda-a583-5b8f52ce7a7b.PNG)

## Jacoco
Al final de hacer los test hemos conseguido llegar a una cobertura del 97%. Solo tenemos 1 misses.
![Captura](https://user-images.githubusercontent.com/55651737/209404443-61ac01f4-a5a4-4d0a-ba95-f83ae23cef86.PNG)

## CDP
CDP no ha encontrado ningún código duplicado asi que no hace falta cambiar nada.
![Captura](https://user-images.githubusercontent.com/55651737/209405098-a2b2157f-fa04-4880-b0f9-95553d571ce3.PNG)

## PMD
PMD no ha encontrado ningún problema en el código fuente.
![Captura3](https://user-images.githubusercontent.com/55651737/209405194-9dd8af60-7e96-47ad-9b4b-de78a65c0a1e.PNG)

## FindBugs
FindBugs ha encontrado 2 bugs que intentaremos solucionar en la respectiva issue.
![Captura](https://user-images.githubusercontent.com/55651737/209405323-16ac6ee1-06ef-4810-8f8f-adf44069d5ca.PNG)
Tras el mantenimiento se han conseguido eliminar los 2 bugs que aparecian inicialmente, aunque ha aparecido uno más que nos sugiere hacer estática la clase cliente, lo cuál nos impide utilizar la implementación actual por lo que hemos determinado que no es suficientemente importante para cambiar la estructura de buena parte del programa por un bug menor.

## Checkstyle
Checkstyle ha encontrado 43 errores de estilo que intentaremos solucionar en su respectiva issue.
![Captura3](https://user-images.githubusercontent.com/55651737/209405413-35174281-a675-4cd6-afb3-7a114c1024f7.PNG)

## JavaDoc
Comentarios en Methods y Clases

# Estado después del mantenimiento
Se han solucionado parte de los errores reportados en CheckStyle, FindBugs, y Surfire. El miss del report de Jacoco es irremediable pues indica que no estamos usando el constructor de la clase aunque nunca es necesario hacerlo. Los comentarios han sido añadidos tras ver que el report de JavaDocs no mostraba nada.

SurFire Report después del mantenimiento:
![Captura](https://user-images.githubusercontent.com/55651737/209414145-12e12dd4-f202-4b76-bfee-88c70ed5a828.PNG)
