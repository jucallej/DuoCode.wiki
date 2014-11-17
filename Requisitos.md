Este documento está organizado con una serie de url que representan los distintos recursos que se pueden consultar, y después los métodos get, post, put etc.

Si el método tiene parámetros que necesita se especificará, y después se pondrá un ejemplo de lo que devolvería el método.

Está basado en la base de datos (antigua) https://github.com/jucallej/DuoCode/blob/master/bd-tfg.jpg 

# localhost/duocode/rest/temas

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

# localhost/duocode/rest/temas/idTema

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

# localhost/duocode/rest/lecciones/

El get nos devuelve las lecciones que existen

**GET** ->

{
"lecciones": 
["localhost/duocode/rest/lecciones/idLeccion1", "localhost/duocode/rest/lecciones/idLeccion2"]
}

Con el post creamos una lección nueva (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** {"titulo": "tituloTema", "descripcion": "descripcionTema", "idUsuario": "idDelUsuario", "idEjercicios": ["idEjercicio1", "idEjercicio2"]} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idLeccionNuevo"}

# localhost/duocode/rest/lecciones/idLeccion

El get nos devuelve los datos de la lección, y los ejercicios que tiene la lección

**GET** ->

{
"titulo": "titulo de la leccion (ej. bucles facil)",
"descripcion" : "descripción de la leccion (ej. primeros bucles para practicar)",
"fechaCreacion": "17/11/2014",
"ejercicios": 
["localhost/duocode/rest/temas/ejercicios/idEjercicio1", "localhost/duocode/rest/ejercicios/idEjercicio2"]
}

Con el put modificamos una lección (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** {"titulo": "tituloTema", "descripcion": "descripcionTema", "idUsuario": "idDelUsuario", "idEjercicios": ["idEjercicio1", "idEjercicio2"]} ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idLeccionNuevo"}

Con el delete borramos la leccion completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

# localhost/duocode/rest/ejercicios

El get nos devuelve los ejercicios que existen

**GET** ->

{
"ejercicios": 
["localhost/duocode/rest/temas/ejercicios/idEjercicio1", "localhost/duocode/rest/ejercicios/idEjercicio2"]
}

Con el post creamos un ejercicio nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** ({"idUsuario": "idDelUsuario", "idEnunciados": ["idEnunciado1", "idEnunciado2"]}) ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

"id": "idEjercicoNuevo"}

# localhost/duocode/rest/ejercicios/idEjercicio

El get nos devuelve los datos del ejercicio, y los enunciados que tiene el ejercicio (con el id de los lenguajes asociados)

**GET** -> 

{
"fechaCreacion": "17/11/2014",
"enunciados": 
[{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado1", "idLenguaje": "1"},
{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado2", "idLenguaje": "2"}]
}//1 podría ser java y 2 podría ser c por ej.

Con el PUT modificamos un ejercicio (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** ({"idUsuario": "idDelUsuario", "idEnunciados": ["idEnunciado1", "idEnunciado2"]}) ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
}

Con el delete borramos un ejercicio completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

# localhost/duocode/rest/enunciados

El get nos devuelve los enunciados que existen

**GET** -> 

{
"enunciados": 
[{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado1", "idLenguaje": "1"},
{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado2", "idLenguaje": "2"}]
}//1 podría ser java y 2 podría ser c por ej.

Con el post creamos un enunciado nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** ({"idLenguaje": "idDelLenguaje", "codigo": "codigo del enunciado", "idUsuario": "idDelUsuario") ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idEnunciadoNuevo"}

# localhost/duocode/rest/enunciados/idEnunciado

El get nos devuelve los datos del enunciado

**GET ->**

{
"fechaCreacion": "17/11/2014",
"codigo": "codigo del enunciado a resolver",
"idLenguaje" : "idLenguaje1",
}

Con el put modificamos un enunciado (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** ({"idLenguaje": "idDelLenguaje", "codigo": "codigo del enunciado", "idUsuario": "idDelUsuario") ->

{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)}

Con el delete borramos un enunciado completamente

**DELETE** {"idUsuario": "idDelUsuario"} ->

{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

# A partir de aquí está sin modificar ¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡¡
# localhost/duocode/rest/candidatos/

El GET devuelve todos los candidatos que hay

**GET** ->

{
[{"candidato" : "localhost/duocode/rest/candidatos/idCandidato1"},
{"candidato" : "localhost/duocode/rest/candidatos/idCandidato2"},]
}

POST generamos un nuevo candidato (suponemos que al final esta petición post tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

*POST (Codigo, idEjercicio, idLenguaje, idUsuario)* -> 

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error 
"idCandidato": "idCandidatoX"
}


# localhost/duocode/rest/candidatos/idCandidato

El GET devuelve los datos de un candiadato

*GET* ->
{
"enunciado" : "localhost/duocode/rest/temas/idTema/idEjercicio/idEnunciado1", "idLenguaje" : "1",
"votos" : "nº de votos",
"idUsuarioCreador" : "idUsuario", //El usuario que lo ha generado
"votos" :
[{idUsuarioVoto":"idUsuarioVoto1"},
{idUsuarioVoto":"idUsuarioVoto2"}]
}

PUT para modificar el número de votos  (suponemos que al final esta petición post tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

*PUT (votoPositivo/Negativo, idUsuario)* ->

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario ya ha votado)
}



*localhost/duocode/rest/usuario/*

El GET devuelve el id del usuario para consultar los datos con más precisión

*GET (correo/nick)* -> //O como lo identifiquemos

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. no existe usuario para ese correo/nick lo que sea)
"usuario" : "localhost/duocode/rest/usuario/idUsuario"
}

POST generamos un nuevo usuario. Esto se rellenará con mas datos en el futuro cuando decidamos el tipo de login

*POST (informacionVaria)* -> 

{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error
"idUsuario": "idUsuario"
}



*localhost/duocode/rest/usuario/idUsuario*

El GET devuelve la informacion asociada a un usuario, menos los votos a un candidato, si ha creado candidatos y las lecciones que ha completado (suponemos que al final esta petición get tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando no comprobaremos ni le pasaremos la contraseña ni nada similar)

*GET* ->

{
"nick" : "nickDelUsuairo",
//Información varia que se ira ampliando
"temasEmpezados" : [ {"tema" : "localhost/duocode/rest/temas/idTema1"},
{"tema" : "localhost/duocode/rest/temas/idTema2"}],
"favoritos" : [{"enunciado" : "localhost/duocode/rest/temas/idTema/idEjercicio/idEnunciado1"},
{"enunciado" : "localhost/duocode/rest/temas/idTema/idEjercicio/idEnunciado2"}]
}



*localhost/duocode/rest/lenguajes/*

El GET devuelve la información de todos los lenguajes que hay, y su nombre descriptivo

*GET* ->

{
"lenguajes" : [{"idLenguaje" : "idLenguaje1", "nombre" : "Java"},
{"idLenguaje" : "idLenguaje2", "nombre" : "C++"}]
}