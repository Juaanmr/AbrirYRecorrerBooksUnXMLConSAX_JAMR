# XML con SAX, segunda versión

El ejercicio de [AbrirYRecorrerUnXMLConSAX_JAMR](https://github.com/Juaanmr/AbrirYRecorrerUnXMLConSAX_JAMR) con otro fichero: un catálogo de 12 libros en inglés, con más datos de cada uno. Es una práctica de Acceso a Datos, de 2.º de DAM (diciembre de 2023).

## Qué hace

Recorre `books.xml` con SAX, sin cargarlo entero en memoria, con dos listados:

- **Completo**: todos los datos de cada libro, también el género, el precio y la descripción (`LibrosBooksSAXhandler`).
- **Corto**: pensado para el título y el autor (`TitulosBooksSAXhandler`).

## Cómo probarlo

Abre la carpeta `Practica 1.5. MasChungo` en NetBeans y ejecuta el proyecto. Tal como está, saca el listado corto; para ver el completo, quita el comentario de la otra llamada en `UsaAccesoBooksXMLSAX.java`. Está hecho con Java 17.

## Qué se puede mejorar

Quedan dos restos del fichero anterior:

- El listado corto busca la etiqueta `Titulo`, que aquí se llama `title`, y por eso solo escribe los autores.
- El completo escribe el código del libro donde dice «Publicado en», porque aquí el atributo es `id` y no el año.
