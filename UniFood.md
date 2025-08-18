Bienvenidos al proyecto parte 1 de Estructura de datos y algoritmos, en este proyecto se veran actualizaciones de código según la implementación del mismo, se irá actualizando mediante el conocimiento de la materia se vaya expandiendo. Así mismo recordar que este proyecto es un molde por y para los estudiantes de la universidad de la sabana, sin embargo su codigo puede ser reutilizable para cualquier tipo de modelo con los mismo objetivos y necesidad de algoritmos.

Explicación y seguimiento de código

# Base de datos y uso de estructura de datos

<img width="501" height="450" alt="Screenshot 2025-08-18 at 12 51 42 PM" src="https://github.com/user-attachments/assets/b555ab89-d4cd-4972-9c80-67ea2c137778" />

Por medio del uso de listas creamos una mini base de datos en un archivo externo paras poder permitirnos que nuestro código principal se vea más limpio. 
En este bloque de codigo podemos encontrar listas anidadas con la infromación restaurante-plato-precio, caracteristicas escenciales al momento de tomar la desición de que alimento consumir (factores de elección). Este primer bloque de codigo representa la parte vital de nuestro archivo main ya que en este guardamos toda la infromación relacionada a los restaurantes de la universidad. Este metodo nos permite tener expanción a futuro ya que actualmente contamos con platos seleccionados para la esta primera entrega del proyecto, representando las bases pero también un testeo del funcionamiento y lo que puede llegar a ser el programa.

## Funciones claves del programa 

Como bien sabemos las funciones son la mejor manera de distribuir nuestras tareas y reutilizar código usado, esto nos da una visualizacion mucho más entendible y manejabilidad de operaciones futuras.

Filtrador por platos según palabra clave

<img width="459" height="177" alt="Screenshot 2025-08-18 at 1 10 02 PM" src="https://github.com/user-attachments/assets/83fdc3e0-11f2-4478-9a42-b7d68c0c4383" />

En este primer bloque hicimos uso de una lista llamada resultado, esta se hiria llenando mediante el recorrido de los for. Esto para poder tener una variable que guardara los resultados y facilitar el proceso de mostrado al usuario. Así mismo necesitariamos de un argumento dado por el usuario, esto para poder tener una reutilización del código.

Posteriormente se realizarian los ciclos for, el primer ciclo representa el recorrido de todas las filas de nuestra lista anidada; este primer ciclo tomaria como infromación el nombre del restaurante, nombre del platillo y precio.

Ejemplo: 

`Embarcadero`, `Arroz vegetariano`, `19000`

El segundo ciclo for recorreria la fila, diviendolo elemntos separados y no como elementos de una lista.

Ejemplo: 

`Embarcadero`
`Arroz vegetariano`
`21000`

Finalmente el condicional representa una validacion de similitudes parciales, es decir que no busca igualdad total sino similitudes, esto para facilitar el filtrado y no depender de Strings iguales, en este necesitariamos convertir a String las columnas ya que tenemos un valor en entero y al momento de conpararlo no podramos validar esa similitud parcail; teniendo en cuenta esto se agrega el valor completo de la fila a la lista de resultado y se retorna el resultado.

<img width="477" height="125" alt="Screenshot 2025-08-18 at 1 44 15 PM" src="https://github.com/user-attachments/assets/a16c036b-82bd-43b5-9941-c5cb3820bffb" />

En esta función nos basamos en la misma logica que le primero, utilizando un for que recorria la lista fila por fila, sim embargo cambiabamos poniamos un indice especifico, en este caso el 2, ya que es la posición donde se encuentra nuestor valor numerico.

Esta misma lógica se utilizaria para el filtrado por precio mayor, simplemente cambiamos la variable de uso y el simbolo de comparación.

<img width="477" height="125" alt="Screenshot 2025-08-18 at 1 44 15 PM" src="https://github.com/user-attachments/assets/27aba94c-689f-4e15-b034-e5dec88bad6d" />

Ya para finalizar con el apartado de las funciones, tenemos en la que se filtra el menor precio de todos los restaurantes, esto lo hacemos básicamente con la misma lógica que las anteriores pero haciendo una suposición, esto para tener un punto de comparación con los demas y poder llegar a evaluar el menor de todos. 

### Bloque de código de deburación del programa.

<img width="718" height="596" alt="Screenshot 2025-08-18 at 1 57 13 PM" src="https://github.com/user-attachments/assets/c013d353-db7e-459f-b0a6-030640212a6e" />

1. Utilización de variable para el cierre del ciclo while.
2. Definición del ciclo y condición de uso.
3. Menú de preguntas escogidas para identificar la necesidad del usuario y variable para guardar la elección del mismo.
4. Condicional para evaluar la opción que el usuario a ingresado y llamado de las funciones.


