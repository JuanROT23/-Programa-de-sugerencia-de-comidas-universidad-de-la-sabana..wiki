Bienvenidos al proyecto parte 1 de Estructura de datos y algoritmos, en este proyecto se veran actualizaciones de código según la implementación del mismo, se irá actualizando mediante el conocimiento de la materia se vaya expandiendo. Así mismo recordar que este proyecto es un molde por y para los estudiantes de la universidad de la sabana, sin embargo su codigo puede ser reutilizable para cualquier tipo de modelo con los mismo objetivos y necesidad de algoritmos.

Explicación y seguimiento de código

# Librerías necesarias para nuestros métodos:

<img width="264" height="38" alt="Screenshot 2025-09-29 at 10 21 37 AM" src="https://github.com/user-attachments/assets/65b75caa-3982-44a9-a32a-142c76d6ea4f" />

Primero es importante entender que hace cada librería, y como lo implementamos en nuestro sistema

### Libreria math: Esta libreria nos permite hacer uso de formulas matemáticas avanzadas. En este caso para poder hacer el calculo de el IDF necesitamos hacer uso del logaritmo natural para poder hacer el calculo y poder generar una recomendación más personalizada para los usuarios, asimismo el logaritmo nos ayuda a que el score de los platos no crezca de manera exagerada sino que se mantenga, haciendo parte del mismo algoritmo TF-IDF.

### Libreria unicodedata: Esta libreria lo que hace es que maneja caracteres especiales Unicode (tildes, símbolos, emojis, etc.). Esto sirve en nuestro sistema debido a que hay palabras como "comida asiática" que presentan tilte y en verdad aunque gramaticalmente no sea lo mismo, nosotros como personas entendemos el contexto y sabemos que sea lo mismo, por lo que lo hace esto es manejar todos esos caracteres para poder evaluar esas pequeñas cosas que pueden llegar a afectar la busqueda del usuario, asimismo profundaizaremos mas en el proceso que se genera para manejarlo más adelante a la hora de explicar los metodos.

# Base de datos que vamos a utilizar

<img width="963" height="753" alt="Screenshot 2025-09-29 at 6 17 15 PM" src="https://github.com/user-attachments/assets/d35d79eb-9634-4740-8a17-fe71b86b2d55" />

Como podemos observar nuestra base de datos cambio bastante y nos fuimos tambien por un lado mas viable para el mantenimiento de codigo; recordemos que anteriormente utilizabamos listas donde repetiamos el nombre del restaurante en aquellos platos que pertenecian al mismo restaurante, pero a la hora de evaluar uno de los mandamientos o actos de buena costumbre evidenciamos que mucho codigo limpio no habia, asimismo al momento de evaluar nuesto algoritmo nos dimos cuenta que no especificabamos ninguna caracteristica, por lo que empleando los diccionarios nos pudimos dar cuenta que podiamos tener organizado los restaurantes, platos y caracteristicas, esto por medio de diccionarios anidados.

# Metodo para normalizar texto

Para empezar con la explicación de este texto me gustaria recordar la libreria que importanmos llamda unicodedata. 

Primeramente podemos evidenciar una primera linea de codigo un tanto compleja de entender pero ya veran que al momento de generar un sistema de recomendaciones vale mucho la pena, como pueden observar en la primera linea vemos una declaración de la variable texto, dada por le usuario, lo que hace es descomponer la palabras a caracteres, entonces si por ejemplo el usuario escribe comida pasa a "c" , "o" y así con todos los caracteres y al momento de por ejepmlo enfrentarce con una tilte o la "Ñ" lo que hace es separar la letra y el símbolo aparte. 

Seguidamente tenemos una linea de codigo que hace varias cositas por lo que voy a desglozarlo. Primeramente tenemos el for que básicamente recorre cada caracter del texto anterior, seguidamente tenemos el condicional que básicamente verifica si el caracter que esta es tilde o acento, si es uno de estos lo que hace es eliminarlo (eso significa Mn, este es una String de la libreria que basicamente hace eso de ver si es caracter de este estilo, y asimismo este Mn hace parte de una familia como Nd, Ll y demas que hacen diferentes cosas). Finalmente el join une todos esos caracteres que pasaron el filtro y eso es lo que retorna.

# Metodo para procesar la base de datos

<img width="1005" height="573" alt="Screenshot 2025-09-29 at 6 55 07 PM" src="https://github.com/user-attachments/assets/7bbdaf17-2343-4794-a3ce-69d56f64e10e" />

En esta parte del codigo vamos a hacer un elemento crucial para lo que es nuestro algoritmo, y es que básicamente nuestro algortimo lo que hace es trabajar con caracteristicas de tipo texto y comparar que tan unicas son para dar una recomendación más exacta, entonces que es lo que pasa, nosotros en nuestro diccionario tenemos booleanos y enteros para representar tanto el precio como si es vegetariano, por lo que tenemos que cambiar estos valores a texto para asi que nuestro algoritmo lo pueda trabajar. Teniendo en cuenta lo anterior empezamos con un ciclo for para darle a una variable que maneje el nombre del restaurante y el nombre del plato como identificativo, posteriormente crearemos una lista en donde lo que haremos sera asiganar y pasar todas las categorias de nuestro plato por el metodo de normalizar el texto y ponerla en minuscula, asimismo validamos si el boolenano que representa si es vegetariano o no lo cambie en caso de que sea True a vegetariano y en caso de que sea false a no vegetariano, y hariamos lo mismo para los precios, definiendo precios altos, bajos y medios segun criterio propio. Finalmente devolvemos un un diccionario con la identificacion del plato y sus caracteristicas.

# Metodo de creación de vocabulario

<img width="1855" height="241" alt="Screenshot 2025-09-29 at 7 12 19 PM" src="https://github.com/user-attachments/assets/9749305f-0828-4a3f-8578-f6a9750011ae" />

En este metodo vamos a ver lo que es la creacion de nuestro vocabulario, este siendo empleado para al momento de recibir la palabra del usuario, validar que este si se encuentre en las palabras utilizadas en nuestras base de datos. Básicamente lo que hace es crear un conjunto vacia con "set" que eso lo que significa es que este no va a tener repeticiones, entonces si hay 20 platos con caracteristicas de vegetariano y 10 con no vegetariano el solo va dejar una, las demas las elimina y las añade al vocabulario, entonces depués lo que hace es recorrer todo los valores de los platos procesados, entonces solo va a tener las caracteristicas, el las coge y las guarda, para después cambiar el conjunto a una lista y organizarlos de manera alfabetica (por eso el punto sorted), para finalmente devolver este vocabulario.

# Calculos para nuestro algoritmo

## Calculo TF

<img width="428" height="84" alt="Screenshot 2025-09-29 at 7 40 03 PM" src="https://github.com/user-attachments/assets/097e1b16-4f6f-4700-ad67-1699520b1281" />

## Calculo IDF 

<img width="568" height="308" alt="Screenshot 2025-09-29 at 7 40 27 PM" src="https://github.com/user-attachments/assets/b5248450-0f42-4331-9b52-ecf300be06f8" />

### Explicación TF

TF traduce "frecuencia del termino, entonces, lo que calcula es la cantidad de veces que aparece una caracteristica en un plato, y evaluando que tanto se repita en los demás, saca un resultado. Yendonos más tecnicos lo que hace es ver la palabra que busco el usuario y dividirlo por el total de veces que aparece en el documento, para así sacar un resultado.

### Explicación IDF

Ahora con este calculo lo que haremos será ver que tan raro es en docuemento total, es decir y para que quede más claro, supongamos que tenemos 20 platos vegetarianos y por aparte tenemos 3 platos de comida mexicana, entonces si vemos la rareza de cada termino podemos ver que es más unico la comida mexicana que los platos vegetariano, entonces si ahora le sumamos que haya un plato de comida mexicana y vegetariano, podremos dar una recomendación no tan básica sino más bien diferente basandonos solo en la rareza del termino.
