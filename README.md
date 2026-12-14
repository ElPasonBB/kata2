
## Objetivo de la entrega
La entrega tiene como objetivo dominar el manejo de flujos de entrada y salida mediante Streams en Java, incluyendo la validación, filtración, procesamiento y conversión de los datos obtenidos, así como el manejo de los posibles errores que podrían presentarse.

## Compilación y ejecución
En el IDE:
1. Descargar el proyecto, o clonarlo en IntelliJ u otro IDE de preferencia.
2. Situarse sobre el paquete software.ulpgc.kata2 y ejecutar la clase Main.

Usando la terminal:
1. Moverse a la carpeta en la que se ha almacenado la entrega: cd kata2
2. mvn clean compile
3. Ejecutar: java -cp target/classes software.ulpgc.kata2.Main  
   O mejor: mvn exec:java -Dexec.mainClass="software.ulpgc.kata2.Main"

## Dependencias y versión de JDK
Para esta segunda kata se ha utilizado JDK 24, y Maven como gestor.

## Estructura de la entrega y clases principales
En todas las repeticiones, la kata sigue la misma estructura:
- Entidad de dominio (Videogame, implementada como record class por su inmutabilidad): representa una fila del dataset (en este caso y por simplicidad, solo tomamos los datos que nos interesa procesar)
- Puertos (Interfaces DataWriter e ItemLoader): definen los contratos para leer datos a partir de un InputStream y devolver una colección de entidades, y para escribir un mensaje en la salida elegida.
- Adaptadores (StreamDataWriter y StreamItemLoader): implementan la carga, validación y conversión de los datos obtenidos, así como de su volcado en el OutputStream pasado al constructor.
- Caso de uso (CalculateYearlySalesUseCase): procesa la lista de videojuegos y calcula las ventas totales anuales del año pasado al método execute, y lo escribe en el DataWriter pasado al constructor.
- Datasets (vgsales.csv, empty.csv y malformed.csv): datasets a utilizar, incluyendo dos de prueba.
- Clase Main: se encarga de instanciar las clases anteriormente mencionadas y ejecutar el programa.

**NOTA**: en la primera repetición, hay más commits porque incluyen la configuración inicial del proyecto y porque se subieron los .csv de los datasets por separado en lugar de en un único commit, pero el contenido y el orden seguido es exactamente el mismo.

## Flujo Git usado
El flujo Git consistió durante todo el desarrollo de la kata en el salto entre dos ramas principales: master y develop. 
En la rama develop se realizaban los cambios al código, y al terminar y comprobar el correcto funcionamiento de la implementación y los casos de prueba, se hacía el merge hacia la rama principal para posteriormente hacer el push.

Cada repetición se llevó a cabo en una rama develop distinta (develop, develop2 y develop3, concretamente). Se han subido también al repositorio para facilitar la visualización de la evolución del código conforme se iban realizando las repeticiones. La última repetición comparte, evidentemente, todos los commits con la rama master, dado el merge que se realizó antes del push.

De todas formas, por si no fuese lo suficientemente claro, se ha indicado en los commits el comienzo de cada una de las repeticiones.

## Clonación del repositorio
El repositorio puede clonarse muy sencillamente dentro de IntelliJ, únicamente dirigiéndonos a la pestaña Git > Clone > Repository URL, e introduciendo el enlace del repositorio, si se tiene ya un proyecto abierto, o haciendo
simplemente click en "Clone repository" en el menú de bienvenida.

## Repeticiones de la kata
Las repeticiones, como se dijo previamente, se llevaron a cabo en ramas diferentes manteniendo la misma estructura base e introduciendo pequeñas variaciones en los orígenes de entrada y destinos de salida:
- Repetición 1: InputStream desde un archivo .csv y desde una URL. Escritura en fichero y consola.
- Repetición 2: InputStream desde un archivo .csv y desde memoria (ByteArrayInputStream). Escritura en fichero y consola.
- Repetición 3: InputStream desde un archivo .csv y desde una URL. Escritura en fichero y memoria (ByteArrayOutputStream).

## Evidencias de verificación o pruebas realizadas
Se probó el código utilizando breakpoints (como se puede ver en el vídeo explicativo del final de este README), junto con la clase Main mediante impresiones por consola y verificaciones en memoria/fichero.
A continuación se muestran las evidencias pertenecientes a la versión final del código:  


**Salida por consola: fila mal formada, URL incorrecta, resultado escrito en memoria para la lectura del fichero csv y de la URL (mismo resultado porque es el mismo .csv)**

<img width="1827" height="285" alt="imagen" src="https://github.com/user-attachments/assets/b8f69259-1731-4262-b148-67efc79c2177" />

**empty_summary.txt: fichero vacío**

<img width="348" height="50" alt="imagen" src="https://github.com/user-attachments/assets/decd2e5b-b849-4abd-a20d-47565b275b71" />

**summary.txt: resultado escrito en fichero para la lectura del fichero csv y de la URL (mismo resultado porque es el mismo .csv)**

<img width="427" height="90" alt="imagen" src="https://github.com/user-attachments/assets/fb6ec559-2e75-4430-96c4-5c1f56869163" />

## Enlace al vídeo explicativo
https://drive.google.com/file/d/1dQjBDyj_tQ7NGpSfg-mzb6eDvaJyXcLW/view?usp=sharing
