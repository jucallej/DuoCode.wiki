Este documento está organizado con una serie de url que representan los distintos recursos que se pueden consultar, y después los métodos get, post, put etc.

Si el método tiene parámetros que necesita se especificará, y después se pondrá un ejemplo de lo que devolvería el método.

Está basado en la base de datos ![](https://github.com/jucallej/DuoCode/blob/master/Diagram1.jpeg)

## localhost/duocode/rest/temas

El get nos devuelve todos los temas que existen

**GET** ->

{
"temas":
["localhost/duocode/rest/temas/idTema1", "localhost/duocode/rest/temas/idTema2"]
}

Con el post creamos un tema nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** {"titulo": "tituloTema", "descripcion": "descripcionTema", "idUsuario": "idDelUsuario", "idLecciones": ["idLeccion1", "idLeccion2"]} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos) 

"id": "idTemaNuevo"} 

## localhost/duocode/rest/temas/idTema

El get nos devuelve los datos del tema, y las lecciones que tiene el tema

**GET** ->

{
"titulo": "titulo del tema (ej. bucles)",
"descripcion" : "descripción del tema (ej. los bucles hacen bla bla)",
"fechaCreacion": "17/11/2014",
"lecciones": 
["localhost/duocode/rest/lecciones/idLeccion1", "localhost/duocode/rest/lecciones/idLeccion2"]
}

Con el put modificamos el tema en su totalidad (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** {"titulo": "tituloTema", "descripcion": "descripcionTema", "idUsuario": "idDelUsuario", "idLecciones": ["idLeccion1", "idLeccion2"]} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

Con el delete borramos el tema completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/lecciones/

El get nos devuelve las lecciones que existen

**GET** ->

{
"lecciones": 
["localhost/duocode/rest/lecciones/idLeccion1", "localhost/duocode/rest/lecciones/idLeccion2"]
}

Con el post creamos una lección nueva (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** {"titulo": "tituloTema", "descripcion": "descripcionTema", "idUsuario": "idDelUsuario", "idEjercicios": ["idEjercicio1", "idEjercicio2"], "idPrerrequisitos": ["idLeccion1", "idLeccion4"]} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idLeccionNuevo"}

## localhost/duocode/rest/lecciones/idLeccion

El get nos devuelve los datos de la lección, y los ejercicios que tiene la lección

**GET** ->

{
"titulo": "titulo de la leccion (ej. bucles facil)",
"descripcion" : "descripción de la leccion (ej. primeros bucles para practicar)",
"fechaCreacion": "17/11/2014",
"ejercicios": 
["localhost/duocode/rest/ejercicios/idEjercicio1", "localhost/duocode/ejercicios/idEjercicio2"],
"idPrerrequisitos": ["idLeccion1", "idLeccion4"]
}

Con el put modificamos una lección (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** {"titulo": "tituloTema", "descripcion": "descripcionTema", "idUsuario": "idDelUsuario", "idEjercicios": ["idEjercicio1", "idEjercicio2"], "idPrerrequisitos": ["idLeccion1", "idLeccion4"]} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idLeccionNuevo"}

Con el delete borramos la leccion completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/ejercicios

El get nos devuelve los ejercicios que existen

**GET** ->

{
"ejercicios": 
["localhost/duocode/rest/temas/ejercicios/idEjercicio1", "localhost/duocode/rest/ejercicios/idEjercicio2"]
}

Con el post creamos un ejercicio nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** {"idUsuario": "idDelUsuario", "idEnunciados": ["idEnunciado1", "idEnunciado2"]} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

"id": "idEjercicoNuevo"}

## localhost/duocode/rest/ejercicios/idEjercicio

El get nos devuelve los datos del ejercicio, y los enunciados que tiene el ejercicio (con el id de los lenguajes asociados)

**GET** -> 

{
"fechaCreacion": "17/11/2014",
"enunciados": 
[{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado1", "idLenguaje": "1"},
{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado2", "idLenguaje": "2"}]
}//1 podría ser java y 2 podría ser c por ej.

Con el PUT modificamos un ejercicio (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** {"idUsuario": "idDelUsuario", "idEnunciados": ["idEnunciado1", "idEnunciado2"]} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
}

Con el delete borramos un ejercicio completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/enunciados

El get nos devuelve los enunciados que existen

**GET** -> 

{
"enunciados": 
[{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado1", "idLenguaje": "1"},
{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado2", "idLenguaje": "2"}]
}//1 podría ser java y 2 podría ser c por ej.

Con el post creamos un enunciado nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** {"idLenguaje": "idDelLenguaje", "codigo": "codigo del enunciado", "idUsuario": "idDelUsuario"} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idEnunciadoNuevo"}

## localhost/duocode/rest/enunciados/idEnunciado

El get nos devuelve los datos del enunciado

**GET ->**

{
"fechaCreacion": "17/11/2014",
"codigo": "codigo del enunciado a resolver",
"idLenguaje" : "idLenguaje1",
}

Con el put modificamos un enunciado (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** {"idLenguaje": "idDelLenguaje", "codigo": "codigo del enunciado", "idUsuario": "idDelUsuario"} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)}

Con el delete borramos un enunciado completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/lenguajes/

El GET devuelve la información de todos los lenguajes que hay, y su nombre descriptivo

**GET** ->

{
"lenguajes" : [{"idLenguaje" : "idLenguaje1", "nombre" : "Java"},
{"idLenguaje" : "idLenguaje2", "nombre" : "C++"}]
}

Con el post creamos un lenguaje nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** {"nombre": "nombreDelLenguaje"} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idLenguajeNuevo"}

## localhost/duocode/rest/candidatos/

El GET devuelve todos los candidatos que hay

**GET** ->

{
"candidatos":["localhost/duocode/rest/candidatos/idCandidato1", "localhost/duocode/rest/candidatos/idCandidato2"]
}

POST generamos un nuevo candidato, y le asociamos el usuario que lo ha creado (suponemos que al final esta petición post tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** {"codigo": "codigoDelCandidato", "idEjercicio": "Id del ejercicio resuelto", "idLenguajeDestino": "id del lenguaje en le cual esta escrito el código", "idLenguajeOrigen": "id del lenguaje sobre el que has traducido", "idUsuario": "idDelUsuario"} -> 

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error 
"idCandidato": "idCandidatoX"
}

## localhost/duocode/rest/candidatos/idCandidato

El GET devuelve los datos de un candiadato

**GET** ->
{
"idEjercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "idLenguajeOrigen" : "1", "idLenguajeDestino : "2 lenguaje en el cual esta escrito el codigo", "codigo" : "codigo del candidato",
"idUsuarioCreador" : "idUsuario", //El usuario que lo ha generado
"fechaCreacion": "17/11/2014",
"votos" :
[
{idUsuarioVoto":"idUsuarioVoto1", "voto": "pos"},
{idUsuarioVoto":"idUsuarioVoto2", "voto": "neg"}]
}

PUT excepcionalmente no modificará todo el candidato, sino que servirá para que un usuario pueda votar, o modificar el voto, o eliminarlo (si ya había votado con pos y vuelve a votar con pos, su voto se borra, igual con neg) (suponemos que al final esta petición post tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** {"voto": "pos", //o "neg" 
"idUsuario": "idDelUsuario"} ->

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario ya ha votado)
}

Con el delete borramos un candidato completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/usuarios/

El GET devuelve el id del usuario para consultar los datos con más precisión. La idea es que el usuario pueda cambiar de correo o nick sin problema (hay servicios que no te dejan ej. spotify y puede estar bien permitirlo)

**GET** {"correo/nick": "O como lo identifiquemos"} ->

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. no existe usuario para ese correo/nick lo que sea)
"usuario" : "localhost/duocode/rest/usuario/idUsuario"
}

El GET devuelve todos los usuarios, solo si lo pide un administrador (suponemos que al final esta petición get tendrá que ir con una contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando no comprobaremos ni le pasaremos la contraseña ni nada similar)

**GET** {"idUsuario": "idUsuarioAdministrador"} ->

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. no existe usuario para ese correo/nick lo que sea)
"usuarios" : ["localhost/duocode/rest/usuario/idUsuario1", "localhost/duocode/rest/usuario/idUsuario2"]
}

POST generamos un nuevo usuario. Esto se rellenará con mas datos en el futuro cuando decidamos el tipo de login

**POST** {"informacionVaria": "informacionVaria"} -> 

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error
"idUsuario": "idUsuario"
}

## localhost/duocode/rest/usuarios/idUsuario

El GET devuelve la informacion asociada a un usuario (suponemos que al final esta petición get tendrá que ir con una contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando no comprobaremos ni le pasaremos la contraseña ni nada similar)

**GET** ->

{
"nick" : "nickDelUsuairo",
//Información varia que se ira ampliando

"leccionesCompletadas" : ["localhost/duocode/rest/lecciones/idLeccion1", "localhost/duocode/rest/lecciones/idLeccion2"],

"favoritos" : [{"ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "idLenguajeOrigien": "1", "idLenguajeDestino": "2"},
{"ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "idLenguajeOrigien": "3", "idLenguajeDestino": "2"}],

"historialEjercicios" : [{"idEnvio": "1", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "idLenguajeOrigien": "1", "idLenguajeDestino": "2", "codigo": "codigo enviado", "fecha": "17/11/2014", "puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"},
{"idEnvio": "2", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "idLenguajeOrigien": "3", "idLenguajeDestino": "4", "codigo": "codigo enviado", "fecha": "18/11/2014", "puntuacion" : "7 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"}],

"candidatosPropuestos" : ["localhost/duocode/rest/candidatos/idCandidato1", "localhost/duocode/rest/candidatos/idCandidato2"]
}

Con el delete borramos un usuario completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/envios

El GET devuelve todos los envios para que un administrador pueda tener información de los envios (el usuario ya los consigue con el get de usuariso/idUsuario) (suponemos que al final esta petición get tendrá que ir con una contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando no comprobaremos ni le pasaremos la contraseña ni nada similar)

**GET** {"idUsuario" : "idDelUsuario"} ->

{
"envios" : [
{"idUsuario": "idUsuario1", "historialEjercicios" : [{"idEnvio": "1", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "idLenguajeOrigien": "1", "idLenguajeDestino": "2", "codigo": "codigo enviado", "fecha": "17/11/2014", "puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"},
{"idEnvio": "2", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "idLenguajeOrigien": "3", "idLenguajeDestino": "4", "codigo": "codigo enviado", "fecha": "18/11/2014", "puntuacion" : "7 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"}]},

{"idUsuario": "idUsuario2", "historialEjercicios" : [{"idEnvio": "1", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "idLenguajeOrigien": "1", "idLenguajeDestino": "2", "codigo": "codigo enviado", "fecha": "17/11/2014", "puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"},
{"idEnvio": "2", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "idLenguajeOrigien": "3", "idLenguajeDestino": "4", "codigo": "codigo enviado", "fecha": "18/11/2014", "puntuacion" : "7 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"}]}
]
}

Con el PUT corregimos un ejercicio, y también se comprobará si se ha completado la lección y en caso afirmativo se marcará como completada en la BD (suponemos que al final esta petición post tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** {"ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "idLenguajeOrigien": "1", "idLenguajeDestino": "2", "codigo": "codigo enviado en el lenguaje de destino", "idUsuario" : "idDelUsuario"} ->

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario ya ha votado)

"puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"
}