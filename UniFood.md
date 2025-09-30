Bienvenidos al proyecto parte 1 de Estructura de datos y algoritmos, en este proyecto se veran actualizaciones de código según la implementación del mismo, se irá actualizando mediante el conocimiento de la materia se vaya expandiendo. Así mismo recordar que este proyecto es un molde por y para los estudiantes de la universidad de la sabana, sin embargo su codigo puede ser reutilizable para cualquier tipo de modelo con los mismo objetivos y necesidad de algoritmos.

Explicación y seguimiento de código

# Librerías necesarias para nuestros métodos:

<img width="264" height="38" alt="Screenshot 2025-09-29 at 10 21 37 AM" src="https://github.com/user-attachments/assets/65b75caa-3982-44a9-a32a-142c76d6ea4f" />

Primero es importante entender que hace cada librería, y como lo implementamos en nuestro sistema

### Libreria math: Esta libreria nos permite hacer uso de formulas matemáticas avanzadas. En este caso para poder hacer el calculo de el IDF necesitamos hacer uso del logaritmo natural para poder hacer el calculo y poder generar una recomendación más personalizada para los usuarios, asimismo el logaritmo nos ayuda a que el score de los platos no crezca de manera exagerada sino que se mantenga, haciendo parte del mismo algoritmo TF-IDF.

### Libreria unicodedata: Esta librería lo que hace es manejar caracteres especiales Unicode (tildes, símbolos, emojis, etc.). Esto es útil en nuestro sistema porque hay palabras como “comida asiática” que presentan tilde y, aunque gramaticalmente no sea lo mismo, nosotros como personas entendemos el contexto y sabemos a qué se refiere. Lo que hace esta librería es gestionar todos esos caracteres para poder evaluar esos pequeños detalles que pueden llegar a afectar la búsqueda del usuario. Asimismo, profundizaremos más en el proceso que se genera para manejarlo más adelante, a la hora de explicar los métodos.

# Base de datos que vamos a utilizar

<img width="963" height="753" alt="Screenshot 2025-09-29 at 6 17 15 PM" src="https://github.com/user-attachments/assets/d35d79eb-9634-4740-8a17-fe71b86b2d55" />

Como podemos observar, nuestra base de datos cambió bastante y optamos también por un enfoque más viable para el mantenimiento del código. Recordemos que anteriormente utilizábamos listas, donde repetíamos el nombre del restaurante en aquellos platos que pertenecían al mismo restaurante. Sin embargo, al momento de evaluar uno de los mandamientos o buenas prácticas de programación, evidenciamos que no estábamos aplicando un código limpio. Asimismo, al revisar nuestro algoritmo, nos dimos cuenta de que no especificábamos ninguna característica. Por esta razón, al emplear diccionarios, descubrimos que podíamos organizar los restaurantes, los platos y sus características de manera más clara y estructurada, utilizando diccionarios anidados.

# Método para normalizar texto

<img width="708" height="108" alt="Screenshot 2025-09-30 at 2 55 53 PM" src="https://github.com/user-attachments/assets/72dc0374-b8d9-4a41-83ff-6610c7ab9b2a" />

Para comenzar con la explicación de este texto, me gustaría recordar la librería que importamos llamada unicodedata.

En primer lugar, podemos evidenciar una línea de código que, aunque al inicio puede parecer compleja de entender, resulta muy valiosa al momento de generar un sistema de recomendaciones. En esta línea se declara la variable texto, proporcionada por el usuario. Lo que hace es descomponer las palabras en caracteres individuales. Por ejemplo, si el usuario escribe “comida”, esta se transforma en “c”, “o”, “m”, “i”, “d”, “a”. De esta manera, cuando el programa se enfrenta a caracteres especiales, como una tilde o la letra “Ñ”, los separa en la letra base y el símbolo correspondiente.

Posteriormente, encontramos otra línea de código que realiza varias operaciones, por lo que conviene desglosarla. Primero, el for recorre cada carácter del texto previamente descompuesto. Luego, el condicional verifica si el carácter es una tilde o un acento. En caso de serlo, el programa lo elimina. Esto se logra gracias a la cadena "Mn", que pertenece a la librería unicodedata y permite identificar este tipo de caracteres especiales. Cabe resaltar que "Mn" hace parte de una familia de categorías, como "Nd", "Ll", entre otras, que cumplen diferentes funciones de clasificación. Finalmente, el método join se encarga de unir todos los caracteres que pasaron el filtro, y ese es el resultado que retorna la función.

# Método para procesar la base de datos

<img width="1005" height="573" alt="Screenshot 2025-09-29 at 6 55 07 PM" src="https://github.com/user-attachments/assets/7bbdaf17-2343-4794-a3ce-69d56f64e10e" />

En esta parte del código desarrollamos un elemento crucial para el funcionamiento de nuestro algoritmo. Básicamente, este algoritmo trabaja con características de tipo texto y compara qué tan únicas son para poder generar recomendaciones más exactas. Ahora bien, en nuestro diccionario inicial tenemos valores representados como booleanos y enteros, que indican, por ejemplo, si un plato es vegetariano o el precio de este. Dado que nuestro algoritmo opera sobre texto, debemos transformar esos valores en cadenas de caracteres.

Teniendo esto en cuenta, iniciamos con un ciclo for en el que asignamos a una variable el nombre del restaurante y el nombre del plato como identificador único. Posteriormente, creamos una lista en la que se van a almacenar todas las categorías del plato. A cada categoría la pasamos por un método que normaliza el texto y lo convierte en minúscula, asegurando consistencia en los datos.

En este proceso, validamos también el valor booleano que representa si el plato es vegetariano o no: si es True, lo convertimos en la etiqueta “vegetariano”; si es False, en “no vegetariano”. Con el precio seguimos un procedimiento similar, clasificándolo como “alto”, “medio” o “bajo” de acuerdo con un criterio previamente definido.

Finalmente, devolvemos un diccionario que contiene la identificación del plato junto con sus características ya transformadas en texto, listas para ser procesadas por el algoritmo de recomendaciones.


# Método de creación de vocabulario

<img width="1855" height="241" alt="Screenshot 2025-09-29 at 7 12 19 PM" src="https://github.com/user-attachments/assets/9749305f-0828-4a3f-8578-f6a9750011ae" />

En este metodo vamos a ver lo que es la creacion de nuestro vocabulario, este siendo empleado para al momento de recibir la palabra del usuario, validar que este si se encuentre en las palabras utilizadas en nuestras base de datos. Básicamente lo que hace es crear un conjunto vacia con "set" que eso lo que significa es que este no va a tener repeticiones, entonces si hay 20 platos con caracteristicas de vegetariano y 10 con no vegetariano el solo va dejar una, las demas las elimina y las añade al vocabulario, entonces depués lo que hace es recorrer todo los valores de los platos procesados, entonces solo va a tener las caracteristicas, el las coge y las guarda, para después cambiar el conjunto a una lista y organizarlos de manera alfabetica (por eso el punto sorted), para finalmente devolver este vocabulario.

# Cálculos para nuestro algoritmo

## Cálculo TF

<img width="428" height="84" alt="Screenshot 2025-09-29 at 7 40 03 PM" src="https://github.com/user-attachments/assets/097e1b16-4f6f-4700-ad67-1699520b1281" />

## Cálculo IDF 

<img width="568" height="308" alt="Screenshot 2025-09-29 at 7 40 27 PM" src="https://github.com/user-attachments/assets/b5248450-0f42-4331-9b52-ecf300be06f8" />

### Explicación TF

TF significa “frecuencia del término”. Lo que calcula es la cantidad de veces que aparece una característica en un plato y, al evaluar qué tanto se repite en los demás, obtiene un valor de relevancia. En términos más técnicos, lo que hace es contar cuántas veces aparece la palabra que busca el usuario y dividirlo por el total de palabras del documento. De esta forma, se obtiene una medida de qué tan importante es ese término dentro de un texto o conjunto de características.

### Explicación IDF

Por otro lado, IDF corresponde a “inversa de la frecuencia de documentos”. Este cálculo permite identificar qué tan raro o único es un término dentro del conjunto total de documentos. Para que sea más claro, imaginemos que tenemos 20 platos vegetarianos y, en contraste, 3 platos de comida mexicana. Al evaluar la rareza, podemos notar que la categoría comida mexicana es más única que la de platos vegetarianos, ya que aparece en menos documentos.

De esta manera, si encontramos un plato que sea a la vez vegetariano y mexicano, la combinación de ambas características le da un valor especial. Esto permite que el sistema de recomendaciones no se base únicamente en lo más común, sino que pueda ofrecer resultados más diferenciados y específicos, considerando la rareza y la relevancia de los términos analizados.

# Método para recomendar por busqueda

### Imagen 1, parte 1 de método

<img width="891" height="977" alt="Screenshot 2025-09-29 at 9 35 37 PM" src="https://github.com/user-attachments/assets/0cd0fd38-e191-4c02-99c1-438c142f2ca7" />

### Imagen 2, parte final del método

<img width="818" height="1027" alt="Screenshot 2025-09-29 at 9 36 33 PM" src="https://github.com/user-attachments/assets/eb2c0813-fe68-4f05-9a19-201d7b962c9d" />

Esta función recomienda los platos según una palabra clave que el usuario desee. Primero, se normaliza el texto quitando las tildes, mayúsculas o caracteres con el fin de evitar problemas al momento en que el sistema detecta la palabra. Después, del plato elegido se sacan varias características como tipo de cocina, vegetariano, precio bajo, etc. Luego, para búsquedas más naturales, el sistema da un sinónimo a lo que el usuario escriba. Tras esto, se filtra la información con la característica deseadas y muestra todas las posibles opciones. Con esto, se calculan los “puntajes” para aplicar el TF-IDF, donde se mira la frecuencia del termino en el plato escogido y que tan distinto es el termino respecto a los demás platos. Por último, se le muestra al usuario los resultados de mayor a menor y enseña los platos recomendados según nombre, restaurante, precio, etc.

# Método para mostrar al usuario 

<img width="690" height="323" alt="Screenshot 2025-09-29 at 9 37 05 PM" src="https://github.com/user-attachments/assets/aad3736f-bfeb-4e9c-bef6-8536d20dd523" />

Esta función es únicamente para dar una buena presentación al usuario. Para ello, recibe la información de “recomendarPorBusqueda”, en caso de no haber nada, se imprime un mensaje diciendo que no se ha encontrado un resultado con esas características. En caso de encontrarla, se imprime un encabezado mostrando de manera ordenada lo más útil para el usuario.

# Main

<img width="785" height="490" alt="Screenshot 2025-09-29 at 9 37 59 PM" src="https://github.com/user-attachments/assets/041a6553-cdc7-478c-b6f8-79c089e34b2d" />

Una vez superada la parte más difícil, creamos una ventana sencilla con un menú de opciones para que el usuario elija la palabra que desea buscar. Posteriormente, llamamos a cada una de nuestras funciones y, de esta manera, quedaría completo nuestro código.

# Futuros arreglos y actualizaciones 

Para el futuro, nos gustaría contar con una interfaz gráfica que permita presentar el sistema directamente al usuario. Esto podría lograrse utilizando librerías como Tkinter. Consideramos que, así como es importante la parte funcional del programa, también lo es la experiencia de uso. Ejecutar el programa únicamente desde la terminal le resta un poco de atractivo, pero iremos mejorando este aspecto de manera progresiva

# Posibles errores

La sinceridad también hace parte de nuestro crecimiento como desarrolladores, por lo que reconocemos que logramos mejorar el programa en cuanto a generar recomendaciones más personalizadas y profundas. Sin embargo, todavía se presentan algunos problemas, como la dificultad al momento de filtrar por precio bajo, medio o alto. Además, al contar con un número reducido de platos, en ciertas ocasiones no se muestran todas las categorías que el usuario podría necesitar. Por esta razón, consideramos que el ajuste de estos inconvenientes, junto con la expansión del menú, son aspectos importantes que debemos implementar y perfeccionar en futuras entregas.
