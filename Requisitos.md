Este documento está organizado con una serie de url que representan los distintos recursos que se pueden consultar, y después los métodos get, post, put etc.

Si el método tiene parámetros que necesita se especificará, y después se pondrá un ejemplo de lo que devolvería el método.

Está basado en la base de datos ![](https://github.com/jucallej/DuoCode/blob/master/bd-tfg.jpeg)

## localhost/duocode/rest/temas

El get nos devuelve todos los temas que existen

**GET** ->

Response:
{
"temas":
["localhost/duocode/rest/temas/idTema1", "localhost/duocode/rest/temas/idTema2"]
}

Con el post creamos un tema nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** 

Payload:
{"titulo": "tituloTema", "descripcion": "descripcionTema", "orden": "int con el orden en el que lo quieres mostrar"}

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos) 

"id": "idTemaNuevo"} 

## localhost/duocode/rest/temas/idTema

El get nos devuelve los datos del tema, y las lecciones que tiene el tema

**GET** ->

Response:
{
"titulo": "titulo del tema (ej. bucles)",
"descripcion" : "descripción del tema (ej. los bucles hacen bla bla)",
"fechaCreacion": "17/11/2014",
"lecciones": 
["localhost/duocode/rest/lecciones/idLeccion1", "localhost/duocode/rest/lecciones/idLeccion2"], 
"orden": "int con el orden en el que lo quieres mostrar"
}

Con el put modificamos el tema en su totalidad (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** 

Payload:
{"titulo": "tituloTema", "descripcion": "descripcionTema", "orden": "int con el orden en el que lo quieres mostrar"} 

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

Con el delete borramos el tema completamente

**DELETE** 

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/lecciones/

El get nos devuelve las lecciones que existen

**GET** ->

Response:
{
"lecciones": 
["localhost/duocode/rest/lecciones/idLeccion1", "localhost/duocode/rest/lecciones/idLeccion2"]
}

Con el post creamos una lección nueva (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** 

Payload:
{"titulo": "tituloTema", "descripcion": "descripcionTema", "explicacion": "explicacionLarga", "orden": "int con el orden en el que lo quieres mostrar", "idTema": "int con el id del tema al que pertenece", "idEjercicios": ["idEjercicio1", "idEjercicio2"], "leccionesDesbloqueadoras": ["idLeccion1", "idLeccion4"]}

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idLeccionNuevo"}

## localhost/duocode/rest/lecciones/idLeccion

El get nos devuelve los datos de la lección, y los ejercicios que tiene la lección

**GET** ->

Response:
{
"titulo": "titulo de la leccion (ej. bucles facil)",
"descripcion" : "descripción de la leccion (ej. primeros bucles para practicar)",
"explicacion":"explicacion larga",
"fechaCreacion": "17/11/2014",
"ejercicios": 
["localhost/duocode/rest/ejercicios/idEjercicio1", "localhost/duocode/ejercicios/idEjercicio2"],
"leccionesDesbloqueadoras": ["idLeccion1", "idLeccion4"],
"orden": "int con el orden en el que lo quieres mostrar",
"idTema": "int con el id del tema al que pertenece"
}

Con el put modificamos una lección (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

Si el usuario quiere marcar como completada la lección, rellenará "idUsuarioCompletaLeccion" y "lenguajeCompletadoLeccion". Si el administrador quiere modificar la lección rellenará "leccion".

**PUT** 

Payload:
{"idUsuarioCompletaLeccion" : "idUsuario que cree que ha completado la leccion (se comprueba que ha acertado los ej) (inexistente si es para modificar la leccion)",
"lenguajeCompletadoLeccion" : "lenguaje en el que el usuario cree que ha completado la leccion (inexistente si es para modificar la leccion)",
"leccion" : {"titulo": "tituloTema", "descripcion": "descripcionTema", "explicacion":"explicacion larga", "idEjercicios": ["idEjercicio1", "idEjercicio2"], "leccionesDesbloqueadoras": ["idLeccion1", "idLeccion4"], "orden": "int con el orden en el que lo quieres mostrar", "idTema": "int con el id del tema al que pertenece"}
}->

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idLeccionNuevo"}

Con el delete borramos la leccion completamente

**DELETE** 

Header:
{"idUsuario": "idDelUsuario"}
 ->

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/ejercicios

El get nos devuelve los ejercicios que existen

**GET** ->

Response:
{
"ejercicios": 
["localhost/duocode/rest/temas/ejercicios/idEjercicio1", "localhost/duocode/rest/ejercicios/idEjercicio2"]
}

Con el post creamos un ejercicio nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** 

Payload:
{
"nombre": "nombreDelEjercicio", "enunciados":[]
}

Header:
{"idUsuario": "idDelUsuario"}
 ->

Response:
{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

"id": "idEjercicioNuevo"}

## localhost/duocode/rest/ejercicios/idEjercicio

El get nos devuelve los datos del ejercicio, y los enunciados que tiene el ejercicio (con el id de los lenguajes asociados)

**GET** -> 

Response:
{
"fechaCreacion": "17/11/2014",
"enunciados": 
[{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado1", "nombreLenguaje": "Java"},
{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado2", "nombreLenguaje": "C++"}]
}

Con el delete borramos un ejercicio completamente

**DELETE**
 
Header:
{"idUsuario": "idDelUsuario"}
 ->

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/enunciados

El get nos devuelve los enunciados que existen

**GET** -> 

Response:
{
"enunciados": 
[{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado1", "nombreLenguaje": "Java"},
{"enunciado":"localhost/duocode/rest/enunciados/idEnunciado2", "nombreLenguaje": "C++"}]
}

Con el post creamos un enunciado nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** 

Payload:
{"nombreLenguaje": "nombreDelLenguaje", "codigo": "codigo del enunciado", "idDelEjercicioQueResuelve": "1"} ->

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)
"id": "idEnunciadoNuevo"}

## localhost/duocode/rest/enunciados/idEnunciado

El get nos devuelve los datos del enunciado

**GET** ->

Response:
{
"fechaCreacion": "17/11/2014",
"codigo": "codigo del enunciado a resolver",
"nombreLenguaje" : "nombreLenguaje1",
"idDelEjercicioQueResuelve": "1"
}

Con el put modificamos un enunciado (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** 

Payload:
{"nombreLenguaje": "nombreDelLenguaje", "codigo": "codigo del enunciado", "idDelEjercicioQueResuelve": "1"} ->

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)}

Con el delete borramos un enunciado completamente

**DELETE** 

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/lenguajes/

El GET devuelve la información de todos los lenguajes que hay, y su nombre descriptivo

**GET** ->

Response:
{
"lenguajes" : [{"nombre": "Java"}, {"nombre": "C++"}]
}

Con el post creamos un lenguaje nuevo (suponemos que al final esta petición post tendrá que ir con un usuario (que sea administrador) y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** 

Payload:
{"nombre": "nombreDelLenguaje"} 

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos),

"nombreConfirmacion": "nombreLenguajeNuevo"}

## localhost/duocode/rest/candidatos/

El GET devuelve todos los candidatos que hay

**GET** ->

Response:
{
"candidatos":["localhost/duocode/rest/candidatos/idCandidato1", "localhost/duocode/rest/candidatos/idCandidato2"]
}

POST generamos un nuevo candidato, y le asociamos el usuario que lo ha creado (suponemos que al final esta petición post tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**POST** 

Payload:
{"codigo": "codigoDelCandidato", "idEjercicio": "Id del ejercicio resuelto", "nombreLenguajeDestino": "id del lenguaje en le cual esta escrito el código", "nombreLenguajeOrigen": "id del lenguaje sobre el que has traducido"}  

Header:
{"idUsuario": "idDelUsuario"}

Response:
{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error 
"idCandidato": "idCandidatoX"
}

## localhost/duocode/rest/candidatos/idCandidato

El GET devuelve los datos de un candidato

**GET** ->

Response:
{
"idEjercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "nombreLenguajeOrigen" : "1", "nombreLenguajeDestino : "2 lenguaje en el cual esta escrito el codigo", "codigo" : "codigo del candidato",
"idUsuarioCreador" : "idUsuario", //El usuario que lo ha generado
"fechaCreacion": "17/11/2014",
"votos" :
[
{idUsuarioVoto":"idUsuarioVoto1", "voto": "pos"},
{idUsuarioVoto":"idUsuarioVoto2", "voto": "neg"}
]
}

PUT excepcionalmente no modificará todo el candidato, sino que servirá para que un usuario pueda votar, o modificar el voto, o eliminarlo (si ya había votado con pos y vuelve a votar con pos, su voto se borra, igual con neg) (suponemos que al final esta petición post tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** 

Payload:
{"votar": {
        "idUsuario": idDelUsuario,
        "voto": 1 //o 0
}

Response:
{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario ya ha votado)
}

Con el delete borramos un candidato completamente

**DELETE** 

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/usuarios/

El GET devuelve todos los usuarios, solo si lo pide un administrador (suponemos que al final esta petición get tendrá que ir con una contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando no comprobaremos ni le pasaremos la contraseña ni nada similar)

**GET**

Header:
{"idUsuario": "idDelUsuario"}
->

Response:
{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. no existe usuario para ese correo/nick lo que sea)
"usuarios" : ["localhost/duocode/rest/usuario/idUsuario1", "localhost/duocode/rest/usuario/idUsuario2"]
}

## localhost/duocode/rest/usuarios/idUsuario

El GET devuelve la informacion asociada a un usuario (suponemos que al final esta petición get tendrá que ir con una contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando no comprobaremos ni le pasaremos la contraseña ni nada similar)

**GET** 

Header:
{"idUsuario": "idDelUsuario"}
->

Response:
{
"nick" : "nickDelUsuairo",

"leccionesCompletadas" : ["localhost/duocode/rest/lecciones/idLeccion1", "localhost/duocode/rest/lecciones/idLeccion2"],

"favoritos" : [{"ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "nombreLenguajeOrigien": "Java", "nombreLenguajeDestino": "C++"},
{"ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "nombreLenguajeOrigien": "Python", "nombreLenguajeDestino": "C++"}],

"historialEjercicios" : [{"idEnvio": "1", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "nombreLenguajeOrigien": "Java", "nombreLenguajeDestino": "C++", "codigo": "codigo enviado", "fecha": "17/11/2014", "puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"},
{"idEnvio": "2", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "nombreLenguajeOrigien": "Python", "nombreLenguajeDestino": "Perl", "codigo": "codigo enviado", "fecha": "18/11/2014", "puntuacion" : "7 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"}],

"candidatosPropuestos" : ["localhost/duocode/rest/candidatos/idCandidato1", "localhost/duocode/rest/candidatos/idCandidato2"]
}

Con el delete borramos un usuario completamente

**DELETE** 

Header:
{"idUsuario": "idDelUsuario"}

Response:
{"error" : "no", 
//Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario no tiene permisos)

## localhost/duocode/rest/envios

El GET devuelve todos los envios para que un administrador pueda tener información de los envios (el usuario ya los consigue con el get de usuariso/idUsuario) (suponemos que al final esta petición get tendrá que ir con una contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando no comprobaremos ni le pasaremos la contraseña ni nada similar)

**GET** 

Header:
{"idUsuario": "idDelUsuario"}
->

Response:
{
"envios" : [
{"idUsuario": "idUsuario1", "historialEjercicios" : [{"idEnvio": "1", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "nombreLenguajeOrigien": "Java", "nombreLenguajeDestino": "C++", "codigo": "codigo enviado", "fecha": "17/11/2014", "puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"},
{"idEnvio": "2", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "nombreLenguajeOrigien": "Python", "nombreLenguajeDestino": "Perl", "codigo": "codigo enviado", "fecha": "18/11/2014", "puntuacion" : "7 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"}]},

{"idUsuario": "idUsuario2", "historialEjercicios" : [{"idEnvio": "1", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "nombreLenguajeOrigien": "Java", "nombreLenguajeDestino": "C++", "codigo": "codigo enviado", "fecha": "17/11/2014", "puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"},
{"idEnvio": "2", "ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio2", "nombreLenguajeOrigien": "Python", "nombreLenguajeDestino": "Perl", "codigo": "codigo enviado", "fecha": "18/11/2014", "puntuacion" : "7 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"}]}
]
}

Con el PUT corregimos un ejercicio, y también se comprobará si se ha completado la lección y en caso afirmativo se marcará como completada en la BD (suponemos que al final esta petición PUT tendrá que ir con un usuario y contraseña ya sea median la propia petición http, mediante digest, o lo que usemos al final. Al principio para ir probando le pasaremos el id del usuario, aunque esto podrá cambiar)

**PUT** 

Payload:
{"ejercicio" : "localhost/duocode/rest/ejercicios/idEjercicio1", "nombreLenguajeOrigien": "Java", "nombreLenguajeDestino": "C++", "codigo": "codigo enviado en el lenguaje de destino"} ->

Header:
{"idUsuario": "idDelUsuario"}

Response:
{
"error" : "no", //Si error es no todo ha ido bien, si es si, o tiene otra mensaje descriptivo ha habido un error (ej. el usuario ya ha votado)

"puntuacion" : "2 (suponemos que será un int y que a partir de un umbral lo consideraremos correcto)"
}