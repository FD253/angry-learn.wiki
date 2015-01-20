Acá detallamos qué datos se necesitan trackear y cómo se van a manejar.

La idea es que cuando un usuario se loguea desde la app se comienzen a registrar datos en su nombre.
El usuario juega. Cada juego agrega datos propios a este conjunto creado al iniciar sesión.
En algún momento (hay que decidirlo bien) ese conjunto de datos se trata de enviar al backend y se quita de la app.
Es decir que cuando la app se comunica con el backend para pasarle los datos, y éste le confirma que los guardó, la app se deshace de esos datos y se prepara para registrar nuevos de la misma manera que cuando el usuario se logueó.


[Tachado significa que hay que ampliarlo con lo que se nos ocurra]

#Sesión
- Nombre de usuario
- Niveles desbloqueados (Acá se pueden agregar los siguientes a esos quizás al completar un nivel)

#Juegos

##Ritmo
- Al empezar a jugar un nivel
- ~~Qué nivel empezó a jugar~~
- En qué momento jugó
- Qué puntuación obtuvo

##Karaoke
- Si es correcto o incorrecto (el item, ver si se especifica más, por ejemplo apenas mal, mal,  muy mal, etc)
- Tipo de letra elegida
- Tiempo transcurrido entre comenzar y correcto/incorrecto

##Trazos
- Nivel jugado
- Tiempo que lleva completarlo
- Puntuación del nivel