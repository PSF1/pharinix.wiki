# Command's list

## Módulo 'Pharinix'

###### Licencia: 'GNU GENERAL PUBLIC LICENSE Version 2'

###### core versión 2.11.12, Copyright (c), 2015, Pedro Pelaez (aaaaa976@gmail.com)

Light weight framework with many interesting features. Data model with unix like security, configurable with it self, URL rewrite and mapping, etc... it's the perfect backend to your application. [Ver más información.](https://github.com/PSF1/pharinix "Ver más información.")


Añade 162 comando(s):

### APCClear

Clear PHP APC cache.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addBlockToPage

Añade un bloque a una página.

#### Parámetros

* `string` / `page` : Nombre de página.
* `string` / `idcol` : ID de columna donde poner el bloque.
* `string` / `cmd` : Comando a ejecutar.
* `string` / `parameters` : Parámetros de comando, debe ser una cadena codificada como URL.
* `integer` / `priority` : Orden de bloques. Por defecto 0, el primero.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addBooting

Añade un comando, con parametros, al proceso de arranque. Será ejecutado con cada petición.

#### Parámetros

* `string` / `cmd` : Comando a ejecutar
* `string` / `parameters` : Cadena POST a añadir al comando.
* `integer` / `priority` : Prioridad de ejecución.

#### Respuestas

* `string` / `uid` : ID única, con ella podremos borrar el comando de arranque más tarde.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addFieldFormat

Añade un nuevo formateador de campo.

#### Parámetros

* `string` / `cmd` : Comando que puede formatear el campo.
* `string` / `type` : Tipo básico a formatear.
* `boolean` / `isread` : Puede formatear campos en solo lectura.
* `boolean` / `iswrite` : Puede formatear campos en lectura y escritura.
* `boolean` / `isdefault` : Este formateador es el formateador por defecto para este tipo.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addGroup

Add a new user group to Pharinix.

#### Parámetros

* `string` / `group` : Group name

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addNode

Añade un nuevo nodo.

#### Parámetros

* `args` / `any` : Un parámetro por cada campo del tipo.
* `string` / `nodetype` : Origen del tipo de nodo.

#### Respuestas

* `boolean` / `ok` : Nodo añadido True/False.
* `string` / `msg` : Si hubo error, es el mensaje acerca del error
* `integer` / `nid` : ID del nuevo nodo

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### addNodeField

Añade un nuevo campo a un tipo de nodo. Se necesita permido de actualización sobre el tipo de nodo.

#### Parámetros

* `string` / `name` : Nombre de campo
* `string` / `type` : Tipo de campo: longtext, bool, datetime, double, integer, string, password, htmltext, nodesec o otro tipo de nodo
* `boolean` / `iskey` : Cualquier otro registro puede tener el mismo valor. Esta funcionalidad no está usando implementación de base de datos.
* `integer` / `len` : Longitud de campo si lo necesita
* `boolean` / `required` : True/False Campo requerido
* `boolean` / `readonly` : True/False Campo no escribible
* `boolean` / `locked` : True/False Campo de sistema
* `boolean` / `multi` : True/False Campo multivalor, solo se aplica sobre relaciones con otros tipos de nodo.
* `string` / `node_type` : Nombre del tipo de nodo
* `string` / `default` : Valor por defecto
* `string` / `label` : Etiqueta a mostrar
* `string` / `help` : Ayuda sobre el campo

#### Respuestas

* `boolean` / `ok` : True/False Campo añadido
* `string` / `msg` : Si hubo error, es el mensaje acerca del error

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addNodeType

Añade un nuevo tipo de nodo, con un campo de texto con nombre 'title' por defecto.

#### Parámetros

* `string` / `name` : Nombre del tipo de nodo
* `boolean` / `locked` : True/False Campo del sistema. Opcional, por defecto false.
* `string` / `label_field` : Nombre del campo usado como etiqueta al listar nodos. Opcional, por defecto 'title'.

#### Respuestas

* `boolean` / `ok` : True/False Campo añadido
* `string` / `msg` : Si hubo error, es el mensaje acerca del error
* `integer` / `nid` : ID del nuevo tipo de nodo

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addPage

Añade una nueva página.

#### Parámetros

* `string` / `name` : ID de página.
* `string` / `template` : Opcional, ruta del archivo XML de plantilla.
* `string` / `title` : Titulo de página.
* `string` / `description` : Descripción de página.
* `string` / `keys` : Meta palabras clave de página.
* `string` / `url` : URL de página opcional.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addUrl

Añade una nueva URL a la lista rewrite.

#### Parámetros

* `string` / `url` : La nueva URL, relativa a la raíz. Ej. home para http://127.0.0.1/home
* `string` / `cmd` : Cadena codificada como POST con el comando y los parámetros. Ej. command=pageToHTML&page=home

#### Respuestas

* `boolean` / `ok` : TRUE si se añadió la nueva URL.
* `string` / `msg` : Si FALSE contiene el mensaje de error.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### addUser

Añade un nuevo usuario. Todos los parámetros son requeridos.

#### Parámetros

* `string` / `mail` : El correo de usuario.
* `string` / `pass` : La clave en texto plano.
* `string` / `name` : Nombre de usuario o nickname.
* `string` / `title` : Nombre completo de usuario.
* `string` / `group` : Grupo por defecto. Obtiene el valor 'user' si no se especifica.

#### Respuestas

* `boolean` / `ok` : TRUE si el usuario se añadió.
* `string` / `msg` : Si ok es FALSE contiene el mensaje de error.
* `integer` / `nid` : Si ok es TRUE contiene la nueva ID de usuario.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### batch

Ejecuta una serie de comandos. La salida de un comando será los parámetros de entrada del siguiente comando. Siempre llama a captureEndAll al final.

###### (Do a direct output to the client.)

#### Parámetros

* `array` / `starter` : Lista de parametro a mezclar al principio.
* `array` / `commands` : Lista de comandos y parámetros por defecto. Estos parametros, si hay alguno, serán mezclados con la salida del comando anterior, con prioridad de este, y pasados como parámetros combinados. Ej: [['nothing' => 'ignoredparam1=A&ignoredparam2=B'], ['nothing' => 'ignoredparam1=A&ignoredparam2=B'], ...]. Si pasas como comando '#clean' entonces batch limpia la salida mezclada.
* `string` / `echoed` : Si es vacío o no está definido la salida saldrá en la respuesta, sino será pasada como parametros al comando en este parámetro. Ej: 'echoed' => 'echoJson' mostrará al navegador una representación en json de la respuesta.

#### Respuestas

* `args` / `any` : La respuesta final de batch.
* `boolean` / `ok` : Si hubo errores será FALSE, sino no estará definido.
* `string` / `msg` : Si hubo errores será el mensaje de error, sino no estará definido.
* `string` / `error` : Si hubo errores esta definido como cadena con el comando y sus parámetros de entrada, sino no estará definido.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### captureEnd

Su alguno, captura el buffer de salida al navegador actual y lo devuelve.

#### Respuestas

* `string` / `buffer` : La cadena capturada.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### captureEndAll

Se asegura que todos los buffers de salida están cerrados ignorando su contenido.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### captureStart

Comienda la captura un buffer de salida. El motodo de captura tiene control sobre la pila de llamadas, por favor, ejecuta 'captureEndAll' para asegurar que todos los buffers quedan cerrados.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### cfgAddComment

Añade un comentario en la configuración.

#### Parámetros

* `string` / `section` : Sección.
* `string` / `comment` : Comentario de configuración.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgAddPath

Añade una nueva ruta de comandos.

#### Parámetros

* `string` / `path` : Nueva ruta a añadir.

#### Respuestas

* `Path` : Valor de la ruta de comandos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgAddSection

Añade una nueva sección a la configuración.

#### Parámetros

* `string` / `section` : Nombre de sección, debe ser "[nombre]".

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgDelComment

Borra un comentario de configuración.

#### Parámetros

* `string` / `section` : Sección.
* `string` / `comment` : Comentario de configuración a borrar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgDelKey

Borrar una clave/valor de configuración.

#### Parámetros

* `string` / `section` : Sección.
* `string` / `key` : Clave de configuración a borrar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgDelPath

Borrar una ruta de comandos.

#### Parámetros

* `string` / `path` : Ruta a borrar.

#### Respuestas

* `Path` : Valor de la ruta de comandos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgDelSection

Borra una sección de configuración, y todo su contenido.

#### Parámetros

* `string` / `section` : Sección.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgGetConfigPath

Devuelve la ruta del archivo de configuración.

#### Respuestas

* `string` / `path` : Ruta de archivo de configuración.
* `string` / `best` : The best file path.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgGetKeys

Devuelve una lista de claves en la sección de configuración.

#### Parámetros

* `string` / `section` : Sección a listar.

#### Respuestas

* `array` / `keys` : Array of section names.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgGetPath

Devuelve la ruta de comandos.

#### Respuestas

* `Path` : Valor de la ruta de comandos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgGetSections

Devuelve una lista de secciones en la configuración.

#### Respuestas

* `string` / `sections` : Arraay de nombres de sección.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgGetValue

Devuelve el valor de una configuración.

#### Parámetros

* `string` / `section` : Sección a listar.
* `string` / `key` : Clave a leer.

#### Respuestas

* `string` / `value` : Valor de configuración.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### cfgSetValue

Modifica, o añade, un valor de configuración.

#### Parámetros

* `string` / `section` : Sección a listar.
* `string` / `key` : Clave de configuración.
* `string` / `value` : Valor a escribir.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### chCRUDNode

Para cambiar permisos de tipo de nodo o de nodo del que eres propietario.

#### Parámetros

* `string` / `nodetype` : Tipo de nodo al que necesitas cambiar permisos.
* `integer` / `nid` : ID del nodo que necesitas cambiar. Opcional, Si está definido intenta cambiar un nodo, sino intenta cambiar un tipo de nodo.
* `integer` / `segment` : Flag segment to alter, the segments index are ALL = 0, GROUP = 4, OWNER = 8.
* `boolean` / `create` : Create flag.
* `boolean` / `read` : Read flag.
* `boolean` / `update` : Update flag.
* `boolean` / `delete` : Delete flag.

#### Respuestas

* `boolean` / `ok` : TRUE si ha cambiado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### chmod

Cambiar permisos de los comandos de los que eres propietario. Para ejecutar comandos solo se tiene en cuenta el permiso Ejecución.

#### Parámetros

* `string` / `cmd` : Comando al que necesitas cambiar los permisos.
* `integer` / `flags` : Entero con los nuevos permisos.

#### Respuestas

* `boolean` / `ok` : TRUE si ha cambiado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### chmodNode

Para cambiar permisos de tipo de nodo o de nodo del que eres propietario.

#### Parámetros

* `string` / `nodetype` : Tipo de nodo al que necesitas cambiar permisos.
* `integer` / `nid` : ID del nodo que necesitas cambiar. Opcional, Si está definido intenta cambiar un nodo, sino intenta cambiar un tipo de nodo.
* `integer` / `flags` : Entero con los nuevos permisos.

#### Respuestas

* `boolean` / `ok` : TRUE si ha cambiado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### chown

Para cambiar el propietario, y/o el grupo, del comando.

#### Parámetros

* `string` / `cmd` : Comando al que necesitas cambiar de propietario.
* `string` / `owner` : Correo de usuario o ID del nuevo usuario propietario. Si es null, o si no se pasa, el comando no lo cambia, para seleccionar a root debes pasarlo como 0, cero.
* `string` / `group` : Titulo o ID del grupo. Si es null, o se pasa, el comando no lo cambia, para seleccionar a root debes pasarlo como 0, cero.

#### Respuestas

* `boolean` / `ok` : TRUE si ha cambiado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### chownNode

Para cambiar propietario, y/o grupo, del tipo de nodo o nodo.

#### Parámetros

* `string` / `nodetype` : Tipo de nodo al que necesitas cambiar el propietario o tipo del nodo a cambiar.
* `integer` / `nid` : ID del nodo que necesitas cambiar. Opcional, Si está definido intenta cambiar un nodo, sino intenta cambiar un tipo de nodo.
* `string` / `owner` : Correo del usuario o ID del nuevo propietario. Si es null, o si no se define, el comando no lo cambia, para asignar a root debe pasar el valor 0, cero.
* `string` / `group` : Titulo o ID del grupo. Si es null, o si no se especifica, el comando no lo cambia, para indicar root debes pasar el valor 0, cero.

#### Respuestas

* `boolean` / `ok` : TRUE si ha cambiado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### commandHelp

Muestra la ayuda del comando.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### commandHelpWikiExport

Exporta la ayuda de los comandos a un archivo Wiki de GitHub.

#### Parámetros

* `string` / `path` : Ruta de archivo donde exportar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### curlGetFile

Descarga un archivo remoto desde una URL HTTP o HTTPS. (Requiere cURL instalado en PHP.)

#### Parámetros

* `string` / `url` : URL del archivo a descargar.

#### Respuestas

* `booelan` / `ok` : TRUE si la descarga fue bien.
* `string` / `msg` : Si hubo un error este contiene el mensaje de error.
* `string` / `file` : Si la descarga fue bien, contiene la ruta al archivo descargado. Por favor, borre el archivo temporal cuando termine con él.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### delBooting

Borra un comando del proceso de arranque.

#### Parámetros

* `string` / `uid` : ID de referencia del comando de arranque.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### delNode

Borra un nodo.

#### Parámetros

* `integer` / `nid` : ID del nodo a borrar.
* `string` / `nodetype` : Origen del tipo de nodo.

#### Respuestas

* `boolean` / `ok` : True/False nodo borrado
* `string` / `msg` : Si hubo error, es el mensaje acerca del error

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### delNodeField

Borra un campo de nodo. Necesita permiso de borrado sobre el tipo de nodo.

#### Parámetros

* `string` / `nodetype` : Nombre del tipo de nodo
* `string` / `name` : Nombre del campo de nodo a borrar

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### delNodeType

Borra un tipo de nodo. Nota: Este comando altera el limite de ejecución y lo reinicia al valor por defecto de php.ini.

#### Parámetros

* `string` / `name` : Tipo de nodo a borrar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### delPage

Borrar una página.

#### Parámetros

* `string` / `name` : ID de página.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### delUrl

Borra URL de la lista rewrite.

#### Parámetros

* `string` / `url` : La URL a borrar, relativa a la raíz. Ej. home para http://127.0.0.1/home

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### delUser

Borrar un usuario por su ID o correo.

#### Parámetros

* `integer` / `uid` : El id de usuario.
* `string` / `mail` : El correo de usuario.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### echo

Echo the parameters to HTML. This command allow see parameters that come to a command in a pageToHTML block.

###### (Do a direct output to the client.)

###### (Designed to be a communication interface.)

#### Parámetros

* `args` / `any` : Some parameters.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### echoHTML

Evalua, muestra, código HTML+PHP.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `html` : Cadena a evaluar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### echoJson

Muestra al navegador la representación JSON de los parámetros, intenta cambiar la cabecera HTTP al tipo de contenido application/json.

###### (Do a direct output to the client.)

###### (Designed to be a communication interface.)

#### Parámetros

* `args` / `some` : Puede recibir cualquier cantidad de parametros.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### echoSimpleXML

Echo to browser the XML representation of parameters, try to change the HTTP header to Content-type: application/xml.

###### (Do a direct output to the client.)

###### (Designed to be a communication interface.)

#### Parámetros

* `args` / `some` : Puede recibir cualquier cantidad de parametros.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### echoText

Muestra al navegador la representación print_r() de los parámetros, intenta cambiar la cabecera HTTP al tipo de contenido text/plain.

###### (Do a direct output to the client.)

###### (Designed to be a communication interface.)

#### Parámetros

* `args` / `some` : Puede recibir cualquier cantidad de parametros.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### endSession

Cerrar la sesión de usuario.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### execForm

Muestra un formulario para ejecutar un comando.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### executeCommandOnline

Muestra un formulario para definir el comando a ejecutar.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `post` : Parámetros POST codificados como cadena.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### fileMkdir

Create a new folder in server.

#### Parámetros

* `string` / `path` : Path to create.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### fileRm

Remove a file from server.

#### Parámetros

* `string` / `path` : File path to remove.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### formatFieldBool

Formatea campo booleano como lectura o escritura.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldCRUD

Format nodesec field to read or write.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldCRUDAll

Format nodesec all segment field to read or write.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldCRUDGroup

Format nodesec owner group field to read or write.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldCRUDOwner

Format nodesec owner field to read or write.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldDate

Formatea un campo datetime a leer o escribir como fecha.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldDouble

Formatea un campo decimal para leer o escribir.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldHtmltext

Formatea un campo de texto HTML para leer o escribir.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldInteger

Formatea un campo entero para lectura o escritura.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldLongtext

Formatea un campo de texto largo para lectura o escritura.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldPassword

Formatea un campo de clave para lectura o escritura.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### formatFieldString

Formatea un campo de cadena para lectura o escritura.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `fieldname` : Nombre de campo del control de formulario.
* `boolean` / `toread` : El llamador necesita un formulario de lectura.
* `boolean` / `towrite` : El llamador necesita un formulario de escritura.
* `string` / `value` : Valor de campo.
* `integer` / `length` : Longitud máxima de campo.
* `boolean` / `required` : Es un campo requerido.
* `boolean` / `readonly` : Es un campo de solo lectura.
* `boolean` / `system` : Es un campo de sistema, no permite escritura.
* `boolean` / `multivalued` : Es un campo multivalor.
* `string` / `default` : Valor por defecto.
* `string` / `label` : Etiqueta.
* `string` / `help` : Ayuda a escribir formularios.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getBaseJS

Muestra recursos base de javascript con una cabecera de tipo de contenido application/javascript.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getBlocksFromTemplate

Interpreta una plantilla de página y devuelve sus espacios de bloques.

#### Parámetros

* `string` / `page` : Página XML a interpretar

#### Respuestas

* `array` / `blocks` : Lista de espacios de bloques.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getCommandHelp

Lista de ayudas de comandos.

#### Respuestas

* `array` / `help` : Ayuda agrupada por rutas bin. array('bin/html' => array...)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getCommandList

Lista de comandos como array filtrados por el parámetro startby.

#### Parámetros

* `string` / `startby` : Filtrar por el comienzo del nombre de comando.

#### Respuestas

* `array` / `commands` : Lista de resultados

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getNode

Devuelve el contenido del nodo.

#### Parámetros

* `string` / `nodetype` : Tipo de nodo.
* `integer` / `node` : ID de nodo.

#### Respuestas

* `array` / `node` : Array con el contenido del nodo indexado por el nombre de campo.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getNodeHtml

Muestra el contenido del nodo como HTML.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `nodetype` : Tipo de nodo.
* `integer` / `node` : ID de nodo.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getNodeTypeDef

Obtiene array de definición como tipo de nodo.

#### Parámetros

* `string` / `nodetype` : Nombre del tipo de nodo

#### Respuestas

* `integer` / `id` : ID del tipo de nodo
* `string` / `name` : Nombre del tipo de nodo
* `boolean` / `locked` : True/False, ¿es un tipo de nodo del sistema?
* `string` / `label_field` : Nombre del campo usado como etiqueta para listados.
* `array` / `fields` : Array con definiciones de campo. Cada campo es un array con estos elementos: 'name', 'type', 'iskey', 'len', 'required', 'readonly', 'locked', 'default', 'label', 'help', 'multi'.
* `datetime` / `created` : Fecha de creación.
* `integer` / `creator_node_user` : ID del creador.
* `datetime` / `modified` : Fecha de modificación.
* `integer` / `modifier_node_user` : ID del modificador.
* `integer` / `user_owner` : ID del usuario propietario.
* `integer` / `group_owner` : ID del grupo propietario.
* `integer` / `access` : Banderas de acceso. (nodesec)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getNodeTypeDefHtml

Muestra la definición de un tipo de nodo.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `nodetype` : Nombre del tipo de nodo

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getNodeTypeId

Busca el ID de tipo de nodo por nombre

#### Parámetros

* `string` / `name` : Nombre del tipo de nod a buscar.

#### Respuestas

* `integer` / `id` : ID del tipo de nodo. False si no encontrado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getNodeTypeList

Devuelve una lista de tipos de nodos.

#### Respuestas

* `array` / `types` : Array con nombres de tipos de nodos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getNodes

Devuelve una lista de nodos de un tipo de nodo. Todos los nombres de campo deben encerrarse con '´'

#### Parámetros

* `string` / `nodetype` : Tipo de nodo.
* `boolean` / `count` : Booleano, Si true entonces devuelve un número, en un campo 'amount', de nodos pero sin datos del nodo.
* `string` / `fields` : Lista de cadenas separadas por comas. Opcional, por defecto '*'.
* `string` / `where` : Condicion where.
* `string` / `order` : Campos ordenados por.
* `string` / `group` : Campos agrupados por.
* `integer` / `offset` : Indice del primer nodo a devolver. Opcional, por defecto 0.
* `integer` / `length` : Número de nodos a devolver desde el offset. Opcional, por defecto 100.

#### Respuestas

* `array` / `rs` : Array del nodo con la ID como indice. Campos multivalor serán devueltos como array de IDs relacionadas.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getPages

Get the list of page definitions.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### getRWUrls

Devuelve una lista completa de URLs reescritas.

#### Respuestas

* `array` / `list` : Lista de URLs

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getSession

Devuelve datos de sesión de usuario. Peligro! Puede contener información sensible.

#### Respuestas

* `array` / `data` : Array de sesión

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### getVersion

Devuelve la versión de Pharinix.

#### Respuestas

* `string` / `version` : Versión de Pharinix.
* `string` / `meta` : Información de meta datos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### gettextCoreExtract

Escanea Pharinix para encontrar texto en funciones gettext: __(), __e(), n__(), n__e(), p__(), p__e(). Esto explora todos los archivos PHP y JS.

#### Parámetros

* `string` / `language` : Código de idioma del archivo.
* `string` / `reportMsgidBugsTo` : Información de contacto donde reportar fallos de traducción.
* `string` / `lastTranslator` : Nombre y correo del último traductor.
* `string` / `languageTeam` : Equipo de idioma.

#### Respuestas

* `array` / `info` : Información sobre cada directorio escaneado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### gettextExtract

Escanea un directorio para encontrar texto en funciones gettext: __(), __e(), n__(), n__e(), p__(), p__e(). Esto explora todos los archivos PHP, HTML, HTM y JS, los archivos HTML y HTM serán explorados como archivos PHP, por favor, no inserte JavaScript en él.

#### Parámetros

* `string` / `path` : Ruta raíz de archivo a escanear, relativa al directorio raíz de Pharinix.
* `string` / `language` : Código de idioma del archivo.
* `string` / `projectIdVersion` : Versión de software traducida.
* `string` / `reportMsgidBugsTo` : Información de contacto donde reportar fallos de traducción.
* `string` / `lastTranslator` : Nombre y correo del último traductor.
* `string` / `languageTeam` : Equipo de idioma.
* `string` / `po` : Archivo PO donde escribir resultados.

#### Respuestas

* `string` / `previous` : Número de elementos antes del escaneado.
* `string` / `items` : Número de elementos despues del escaneado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### gettextGetCoreTranslation

Devuelve todos los elementos de traducción de Pharinix.

#### Parámetros

* `string` / `language` : Código de idioma.

#### Respuestas

* `string` / `items` : Lista de elementos traducidos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### gettextGetTranslation

Devuelve todos los elementos de traducción.

#### Parámetros

* `string` / `po` : Archivo PO a leer.

#### Respuestas

* `string` / `items` : Lista de elementos traducidos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### gettextModExtract

Escanea un módulo para encontrar texto en funciones gettext: __(), __e(), n__(), n__e(), p__(), p__e(). Esto explora todos los archivos PHP y JS.

#### Parámetros

* `string` / `slugname` : Slugname de módulo.
* `string` / `language` : Código de idioma del archivo.
* `string` / `reportMsgidBugsTo` : Información de contacto donde reportar fallos de traducción.
* `string` / `lastTranslator` : Nombre y correo del último traductor.
* `string` / `languageTeam` : Equipo de idioma.

#### Respuestas

* `array` / `info` : Información sobre cada directorio escaneado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### gettextModNodeTypeExtract

Escanea un tipo de nodo de módulo para encontrar texto en literales de etiquetas y ayuda. Esto usa el archivo meta.json para seleccionar los tipos de nodo a explorar.

#### Parámetros

* `string` / `slugname` : Módulo a explorar.
* `string` / `language` : Código de idioma del archivo.
* `string` / `reportMsgidBugsTo` : Información de contacto donde reportar fallos de traducción.
* `string` / `lastTranslator` : Nombre y correo del último traductor.
* `string` / `languageTeam` : Equipo de idioma.

#### Respuestas

* `string` / `previous` : Número de elementos antes del escaneado.
* `string` / `items` : Número de elementos despues del escaneado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### gettextNodeTypeExtract

Escanea un tipo de nodo para encontrar texto en literales de etiquetas y ayuda.

#### Parámetros

* `string` / `nodetype` : Explora un tipo de nodo.
* `string` / `language` : Código de idioma del archivo.
* `string` / `projectIdVersion` : Versión de software traducida.
* `string` / `reportMsgidBugsTo` : Información de contacto donde reportar fallos de traducción.
* `string` / `lastTranslator` : Nombre y correo del último traductor.
* `string` / `languageTeam` : Equipo de idioma.
* `string` / `po` : Archivo PO donde escribir resultados.

#### Respuestas

* `string` / `previous` : Número de elementos antes del escaneado.
* `string` / `items` : Número de elementos despues del escaneado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### gettextSetCoreTranslation

Guarda una traducción y compila en un archivo MO.

#### Parámetros

* `string` / `language` : Código de idioma.
* `string` / `original` : Texto, inglés, original.
* `string` / `translation` : Texto traducido.

#### Respuestas

* `boolean` / `ok` : TRUE si fue bien.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### goHome

Redirecciona el navegador al inicio.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### goTo

Ejecuta un comando y redirecciona el navegador a una URL 'local'.

#### Parámetros

* `string` / `gtpath` : La ruta URL a la que ir. Ej. 'help/console' para ir a la consola.
* `string` / `cmd` : Un comando opcional para ejecutarlo antes de ir a la URL.
* `args` / `any` : Cualquier cantidad de parametros a pasar al comando.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### hooksAddPermanent

Add a permanent hook handler.

#### Parámetros

* `string` / `hook` : The hook to hand.
* `string` / `file` : File path with the handler code.
* `string` / `func` : Function or method that handle the hook. Ex. foo, or clas::foo

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### hooksDelPermanent

Remove a permanent hook handler.

#### Parámetros

* `string` / `hook` : The hook to hand.
* `string` / `file` : File path with the handler code.
* `string` / `func` : Function or method that handle the hook. Ex. foo, or clas::foo

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### hooksGetRegistered

Obtener información sobre los manejadores de hook registrados.

#### Respuestas

* `array` / `hooks` : Listado de Hooks.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### iconsList

Muestra una lista de iconos de referencia.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### inlineExitRootForm



###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### inlineGetRootForm



###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### inlineLoginForm



###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### inlineLogoutForm



###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### inlineSubNodeTypesForm



###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### install

Install Pharinix

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `root` : Root user email.
* `string` / `rootpass` : Root user password.
* `string` / `dbhost` : MySQL server address.
* `string` / `dbschema` : MySQL data base name.
* `string` / `dbuser` : MySQL user.
* `string` / `dbpass` : MySQL password.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### isBasicNodeFieldType

Identifica un campo de tipo de nodo como tipo básico o si es una referencia a otro tipo de nodo.

#### Parámetros

* `string` / `type` : El tipo de nodo a probar.

#### Respuestas

* `boolean` / `basic` : True/False es un tipo básico

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### isUrl

Consulta la lista de reescritura y devuelve si la url está reescrita.

#### Parámetros

* `string` / `url` : La URL a probar.

#### Respuestas

* `boolean` / `ok` : TRUE si la URL existe.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### listBooting

Obtener la lista de comandos del proceso de arranque.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### localSQLExec

Hace una consultar diractamente a la base de datos local. IMPORTANE: Este comando es muy peligroso !! Protegelo con unos permisos restrictivos, solo root debe ejecutarlo.

#### Parámetros

* `string` / `sql` : Consulta.

#### Respuestas

* `array` / `recordset` : Array con los resultados.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### logClear

Clear a file.

#### Parámetros

* `string` / `path` : File path.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### logTail

Output the last part of file.

#### Parámetros

* `string` / `path` : File path.
* `integer` / `n` : Number of lines, default 25.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### lpClose

Cerrar un monitor de proceso.

#### Parámetros

* `string` / `id` : ID de monitor.

#### Respuestas

* `boolean` / `ok` : TRUE si existe y está cerrado.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### lpDemo

Inicia un proceso de larga duración para permitir ver Monitor en vivo.

#### Parámetros

* `integer` / `step` : Segundos dormido en cada paso. Esta demo tiene 100 pasos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### lpRead

Leer el estado de un monitor de proceso.

#### Parámetros

* `string` / `id` : ID de monitor.

#### Respuestas

* `object` / `monitor` : Objecto monitor.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### lpReadAll

Leer todos los monitores de proceso activos.

#### Parámetros

* `boolean` / `content` : ¿Quieres el estado támbien?

#### Respuestas

* `array` / `monitors` : Listado de objectos monitores.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### lpStart

Iniciar un nuevo monitor de proceso. Los monitores son compatibles con el modo seguro. Solo usuarios con sesión iniciada pueden usar este comando.

#### Parámetros

* `string` / `label` : Etique de proceso global.

#### Respuestas

* `object` / `monitor` : Objeto monitor. La ID está en el atributo id.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### lpViewer

Visor HTML de monitor de procesos.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### man

Obtiene ayuda sobre un comando como array. Ej. man('cmd' => 'man'). Obtiene esta ayuda.

#### Parámetros

* `string` / `cmd` : El comando a consultar.

#### Respuestas

* `array.` / `help` : El array de ayuda.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### manHTML

Muestra ayuda sobre un comando como HTML. Ej. manHTML('cmd' => 'manHTML'), muestra esta ayuda.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `cmd` : El comando a consultar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### manHelpOnline

Muestra un formulario para obtener ayuda sobre un comando.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### menuInlineToHTML

Default inline navigation bar

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### mnuAdd

Add a new menu option.

#### Parámetros

* `string` / `slugname` : A required unique name used how reference
* `bool` / `isbrand` : Show this option how a menu title, or brand
* `bool` / `isnotsudoed` : Show option if the user is not root
* `bool` / `isnotloged` : Show option if the user is not loged
* `bool` / `havegroup` : Show option if the user have the group setup in the field params
* `bool` / `issudoed` : Show option if the user is root
* `string` / `linkto` : URL linked from this option, if set value 'command' it execute the command, and parameters, associated
* `integer` / `parent` : Owner option
* `string` / `title` : Una cadena de titulo para este nodo.
* `bool` / `isloged` : Show option if the user is logged
* `longtext` / `params` : Command parameters if linkto value is 'command'
* `string` / `cmd` : Command to execute if linkto value is 'command'
* `bool` / `opennew` : Open in a new window or tab
* `bool` / `onlyparent` : TRUE if it's only a parent option without action
* `integer` / `order` : Order value, 0 first.
* `string` / `aling` : Menu alignment, it could be center, left or right

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### mnuDel

Remove a menu option.

#### Parámetros

* `string` / `slugname` : A required unique name used how reference
* `boolean` / `recursive` : If TRUE remove submenus too. Default FALSE.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### mnuRenderBrand

Render a menu in HTML how brand items.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `menu` : Menu ID, slugname, to render.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### mnuRenderHead

Render a menu in HTML how inline navigation bar

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `menu` : Menu ID, slugname, to render.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### mnuRenderList

Render a menu in HTML how unorderer list.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `menu` : Menu ID, slugname, to render.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### modGetMeta

Obtiene los meta datos de un módulo.

#### Parámetros

* `slugname` : Nombre del módulo.

#### Respuestas

* `array` / `meta` : Meta información del módulo

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### modGetPath

Obtiene la ruta de instalación de un módulo.

#### Parámetros

* `string` / `name` : Nombre del módulo.

#### Respuestas

* `string` / `path` : Ruta del módulo.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### modGetVersion

Obtiene la versión de un módulo.

#### Parámetros

* `string` / `name` : Nombre del módulo.

#### Respuestas

* `string` / `ver` : Versiòn del módulo.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### modInstall

Instala un módulo.

#### Parámetros

* `string` / `path` : Ruta opcional donde instalar el módulo, relativa al directorio raíz de Pharinix. Si no se define la ruta por defecto es 'usr/'
* `string` / `zip` : Ruta al archivo ZIP con el nuevo módulo.

#### Respuestas

* `booelan` / `ok` : TRUE si la instalación tuvo exito.
* `string` / `msg` : Si hubo errores de instalación contiene el mensaje de error.
* `string` / `path` : Si la intalación fue bien contiene la ruta de instalación.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### modInstallFromGitHub

Instala un módulo desde un proyecto GitHub, debe ser a partir del archivo ZIP de un tag release. (Requiere cURL.)

#### Parámetros

* `string` / `path` : Ruta opcional donde instalar el módulo, relativa al directorio raíz de Pharinix. Si no se define la ruta por defecto es 'usr/'
* `string` / `url` : URL del archivo ZIP de GitHub del módulo­.

#### Respuestas

* `booelan` / `ok` : TRUE si la instalación tuvo exito.
* `string` / `msg` : Si hubo errores de instalación contiene el mensaje de error.
* `string` / `path` : Si la intalación fue bien contiene la ruta de instalación.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### modInstallFromLocalFolder

Install a module from a local folder.

#### Parámetros

* `string` / `path` : Ruta opcional donde instalar el módulo, relativa al directorio raíz de Pharinix. Si no se define la ruta por defecto es 'usr/'
* `string` / `folder` : Path to the folder with the new module.

#### Respuestas

* `booelan` / `ok` : TRUE si la instalación tuvo exito.
* `string` / `msg` : Si hubo errores de instalación contiene el mensaje de error.
* `string` / `path` : Si la intalación fue bien contiene la ruta de instalación.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### modInstalled

Lista los módulos instalados. Solo root puede leer la lista desde la base de datos.

#### Respuestas

* `array` / `modules` : Lista de módulos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### modUninstall

Borrar un módulo.

#### Parámetros

* `string` / `name` : Slugname del módulo a desinstalar.

#### Respuestas

* `booelan` / `ok` : TRUE si la desinstalación tuvo exito.
* `string` / `msg` : Si la desinstalación falló contiene el mensaje de error.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### newID

Devuelve la nueva cadena de ID única.

#### Respuestas

* `string` / `id` : La nueva cadena de ID única.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### nodeList

List nodes.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `nodetype` : Origen del tipo de nodo.
* `string` / `fields` : Lista de cadenas separadas por comas. Opcional, por defecto '*'.
* `string` / `where` : Condicion where.
* `string` / `order` : Campos ordenados por.
* `string` / `group` : Campos agrupados por.
* `integer` / `offset` : Indice del primer nodo a devolver. Opcional, por defecto 0.
* `integer` / `length` : Número de nodos a devolver desde el offset. Opcional, por defecto 100.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### nothing

No hacer nada

###### (Designed to be a communication interface.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### obfPass

Obfuscate a password.

#### Parámetros

* `string` / `pass` : Password to obfuscate.

#### Respuestas

* `string` / `pass` : Raw password.
* `string` / `obf` : Obfuscated password.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### opCacheClear

Clear PHP Opcache.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### pageToHTML

Transforma una página a HTML

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `page` : Página a convertir, ver tabla 'url_rewrite'.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### phpInfo

Muestra la respuesta de phpInfo().

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### poweredBy

Show the power by Pharinix label.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `align` : Text align: left, center, right. Default "left".

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### queryDB

Hace una consulta directa a una base de datos. IMPORTANTE: Este comando es muy peligroso !! Protege este comando con permisos restrictivos, solo root debería ejecutarlo.

#### Parámetros

* `string` / `host` : Nombre del servidor
* `string` / `name` : Nombre de la base de datos.
* `string` / `user` : Nombre de usuario.
* `string` / `pass` : Clave.
* `string` / `sql` : Consulta.

#### Respuestas

* `array` / `recordset` : Array con los resultados.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### registerDebug

Devuelve el contenido del registro del controlador de comandos.

#### Respuestas

* `array` / `val` : Arrat del registro del controlador de comandos.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### remoteAPICall

Call a remote API method

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `host` : Remote host to call.
* `string` / `rcmd` : Comando a ejecutar.
* `string` / `iface` : Remote interface type.
* `args` / `any` : Other parameters.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### rewriteBasicList

Muestra un listado de URLs de sistema.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### rewriteContext

Return the URLs context.

#### Parámetros

* `boolean` / `html` : Echo response how HTML too.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### setMyLang

Configura el idioma de sesión.

#### Parámetros

* `string` / `lang` : El código de idioma, si es '' entonces configura el idioma por defecto del cliente.

#### Respuestas

* `boolean` / `ok` : TRUE si fue bien.
* `array` / `lang` : Configura el idioma de sesión.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### showAreas

Change the debug show_areas configuration to pageToHTML.

#### Parámetros

* `boolean` / `show` : True to show areas.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### sleep

Duerme algunos segundos, no más de 30s.

#### Parámetros

* `integer` / `s` : Segundos a dormir, no más de 30.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### smartyRender

Render a page using Smarty engine.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `page` : Optional. Page to convert, see 'url_rewrite' table.
* `string` / `tpl` : Template file to render, Default file document.tpl.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### startSession

Inicia una sesión de usuario.

#### Parámetros

* `string` / `user` : Correo del usuario para iniciar sesión
* `string` / `pass` : Clave de usuario para entrar.

#### Respuestas

* `boolean` / `ok` : TRUE si la sesión se inició.
* `string` / `id` : ID de sesión a usar como auth_token.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### sudo

Cambia el usuario activo sin salir y entrar. Este es el único metodo para obtener acceso como root, super adminitración. Un usuario puede hacer sudo cuando tiene el grupo sudoers.

#### Parámetros

* `string` / `user` : Correo del usuario a suplantar. Root es 'root@localhost'. Si este parámetro está vacío entonces salimos de sudo.

#### Respuestas

* `boolean` / `ok` : TRUE si la sesión se inició.

#### Permisos

* `Propietario`: root
* `Grupo`: sudoers
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### templateEditor

Mostrar rejilla de edición de plantilla

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### templateEditorList

Muestra una lista json de plantillas. ['default', ...]}

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### templateEditorSave

Guarda una plantilla de usuario desde el editor de plantillas.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `tpl` : HTML de definición de plantilla codificada en base 64.
* `string` / `name` : Nombre de plantilla, debe ser un nombre de archivo compatible.
* `string` / `title` : Titulo por defecto de plantilla.
* `string` / `head` : Meta información codificada en base 64 a añadir a la cabecera HTML.

#### Respuestas

* `boolean` / `ok` : TRUE si fue bien.
* `string` / `msg` : En caso de error el mensaje de error.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### templateToArray

Transforma una plantilla XML a HTML, no construye bloques.

#### Parámetros

* `string` / `template` : XML a convertir

#### Respuestas

* `string` / `name` : Nombre de plantilla.
* `string` / `title` : Titulo de página por defecto.
* `string` / `head` : Contenido de cabecera
* `string` / `body` : Estructura del cuerpo HTML, es interpretada para el editor de plantilla.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### textUrlEncoder

Codifica/Decodifica una cadena como URL. <p>El codificador/decodificador de URL está licenciado bajo licencia Creative Commons Attribution-ShareAlike 2.0, http://creativecommons.org/licenses/by-sa/2.0/, por Eric Meyer, http://meyerweb.com/eric/tools/dencoder/.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### timeLimit

Cambia el limite de tiempo de ejecución de PHP. PELIGRO: Manejar con cuidado, un mal de uso del limite de tiempo puede bloquear el servidor.

#### Parámetros

* `integer` / `s` : Segundos del nuevo limite de tiempo de ejecución. Si es superior a 7200s, o es 0, el limite se marcará en 7200s.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### toJson

Traduce sus parametros a una cadena JSON.

#### Parámetros

* `args` / `some` : Puede recibir cualquier cantidad de parametros.

#### Respuestas

* `string` / `json` : La cadena JSON.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### trace

Añade un nuevo mensaje de traza.

#### Parámetros

* `string` / `command` : Executa un comando
* `array` / `parameters` : Array de parámetros originales
* `array` / `return` : Array de respuestas

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### traceToHTML

Imprimi información de traza en formato HTML.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### translate

Translate a string.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `str` : String to translate.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### updateNode

Modifica un nodo

#### Parámetros

* `string` / `nodetype` : Tipo de nodo del nodo a modificar.
* `integer` / `nid` : ID de nodo.
* `args` / `any` : Un parámetro por cada campo del tipo.

#### Respuestas

* `boolean` / `ok` : True/False nodo modificado
* `string` / `msg` : Si hubo error, es el mensaje acerca del error

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### usageEnd

Captura los recursos consumidos al final

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### usageToHTML

Imprimir recursos consumidos en formato HTML

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### whereis

Obtiene la ruta donde se encuentra el comando.

#### Parámetros

* `string` / `cmd` : El comando a consultar.

#### Respuestas

* `array.` / `path` : La ruta del comando.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'DataTables 1.10.11'

###### Licencia: 'MIT license'

###### datatables versión 1.0, Copyright © 2008-2016, SpryMedia Ltd. - datatables.net/license, Pharinix module by Pedro Pelaez (aaaaa976@gmail.com)

DataTables is a plug-in for the jQuery Javascript library. It is a highly flexible tool, based upon the foundations of progressive enhancement, and will add advanced interaction controls to any HTML table. [Ver más información.](http://datatables.net/ "Ver más información.")


Añade 2 comando(s):

### dtList

Show table interface

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### incDataTables

Import datatable library.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'Bootstrap 3 dialog'

###### Licencia: 'MIT License'

###### pharinix_mod_bootstrap3_dialog versión 1.0, Copyright 2015 javanoob@hotmail.com, Copyright (c), 2015, Pedro Pelaez (aaaaa976@gmail.com)

Make use of Bootstrap Modal more monkey-friendly. [Ver más información.](https://github.com/PSF1/pharinix_mod_bootstrap3_dialog "Ver más información.")


Añade 1 comando(s):

### incBS3Dialog

Print HTML includes to Bootstrap 3 dialog.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'Bootstrap modal'

###### Licencia: 'Apache License Version 2.0, January 2004'

###### pharinix_mod_bootstrap_modal versión 2.2.6, Copyright 2012 Jordan Schroter, Copyright (c), 2015, Pedro Pelaez (aaaaa976@gmail.com)

Extends the default Bootstrap Modal class. Responsive, stackable, ajax and more. [Ver más información.](https://github.com/PSF1/pharinix_mod_bootstrap_modal "Ver más información.")


Añade 1 comando(s):

### incBSModal

Print HTML includes to Bootstrap modal.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'Bootstrap dual listbox'

###### Licencia: 'Apache License, Version 2.0'

###### pharinix_mod_bootstrap_duallistbox versión 3.0.2, Copyright 2013-2014 István Ujj-Mészáros, Copyright (c), 2015, Pedro Pelaez (aaaaa976@gmail.com)

Responsive dual listbox widget optimized for Twitter Bootstrap. [Ver más información.](https://github.com/PSF1/pharinix_mod_bootstrap_duallistbox "Ver más información.")


Añade 1 comando(s):

### incDualListbox

Print HTML includes to duallistbox.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'Bootstrap form validator'

###### Licencia: 'MIT'

###### pharinix_mod_bootstrapvalidator versión 0.5.2, (c) 2013 - 2014 Nguyen Huu Phuoc, Copyright (c), 2015, Pedro Pelaez (aaaaa976@gmail.com)

The best jQuery plugin to validate form fields. Designed to use with Bootstrap 3. [Ver más información.](https://github.com/PSF1/pharinix_mod_bootstrapvalidator "Ver más información.")


Añade 1 comando(s):

### incFormValidator

Print HTML includes to bootstrapvalidator.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'Metis Menu'

###### Licencia: 'MIT'

###### pharinix_mod_metismenu versión 2.0.4, Osman Nuri Okumu?

A jQuery menu plugin.  [Ver más información.](https://github.com/onokumus/metisMenu "Ver más información.")


Añade 2 comando(s):

### incMetisMenu

Print HTML includes to metis menu.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### mmRenderSidebar

Render a menu in HTML how sidebar navigation

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `menu` : Menu ID, slugname, to render.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'Raphaël - JavaScript Vector Library'

###### Licencia: 'MIT License'

###### raphael_js versión 2.1.4, Copyright © 2008-2012 Dmitry Baranovskiy (http://raphaeljs.com), Copyright © 2008-2012 Sencha Labs (http://sencha.com)

Small JavaScript library that should simplify your work with vector graphics on the web. [Ver más información.](https://github.com/PSF1/pharinix_mod_raphael "Ver más información.")


Añade 1 comando(s):

### incRaphaelJS

Print HTML includes to Raphael JS.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'File manager'

###### Licencia: 'GNU GENERAL PUBLIC LICENSE Version 3, 29 June 2007'

###### pharinix_mod_file_manager versión 1.0, Copyright (c), 2016, Pedro Pelaez (aaaaa976@gmail.com)

Pharinix file manager of folders with minimum data base usage. It use CRUD node types access management to access to files. [Ver más información.](https://github.com/PSF1/pharinix_mod_file_manager "Ver más información.")


Añade 6 comando(s):

### pfmDownload

Give download to a file if user can do it.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `path` : Virtual path.
* `boolean` / `inline` : FALSE to force download the file to the client computer, TRUE to integrate in browser.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### pfmGetRoots

Get list of root folders.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### pfmGetRootsSpace

Get list of root folders, and disk space information.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### pfmMount

Add a new root folder.

#### Parámetros

* `string` / `path` : Real path.
* `string` / `name` : Name to use how root.

#### Respuestas

* `boolean` / `ok` : TRUE if ok

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### pfmShowSpace

Show list of root folders, and disk space information.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### pfmTests

Test the driver.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

## Módulo 'phpSysInfo v 3.2.2'

###### Licencia: 'GNU GENERAL PUBLIC LICENSE Version 2, June 1991'

###### phpsysinfo versión 1.5, Copyright (c), 1999-2008, Uriah Welcome (precision@users.sf.net), Copyright (c), 1999-2009, Michael Cramer (bigmichi1@users.sf.net), Copyright (c), 2007-2008, Audun Larsen (xqus@users.sf.net), Copyright (c), 2007-2015, Erkan Valentin, Copyright (c), 2009-2015, Mieczyslaw Nalewaj (namiltd@users.sf.net), Copyright (c), 2010-2012, Damien Roth (iysaak@users.sf.net), Pharinix mod Copyright (c), 2015, Pedro Pelaez (aaaaa976@gmail.com)

phpSysInfo: a customizable PHP script that displays information about your system nicely.  [Ver más información.](https://github.com/PSF1/pharinix_mod_phpsysinfo "Ver más información.")


Añade 11 comando(s):

### psiAddHost

Añade un nuevo host de Pharinix a la lista de hosts, tipo de nodo 'psihost'.

#### Parámetros

* `string` / `title` : Host label.
* `string` / `url` : URL de host de Pharinix.
* `string` / `user` : Nombre de usuario.
* `string` / `pass` : Clave.

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiAddHostForm

Show a add host form.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiAgilmonSidebar

Display host list control how HTML.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiBlock

Muestra información sobre el servidor como HTML.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### psiDelHost

Delete a Pharinix host from host's list.

#### Parámetros

* `string` / `id` : Pharinix host ID.

#### Respuestas

* `boolean` / `ok` : TRUE si fue bien.
* `array` / `trace` : Borrar respuestas de nodo.

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiEditHostForm

Show edit host form.

###### (Do a direct output to the client.)

#### Parámetros

* `integer` / `id` : Host ID to edit.

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiGetIcon

Descargar un icono de sistema.

###### (Do a direct output to the client.)

#### Parámetros

* `string` / `file` : Icono del sistema en PNG a descargar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### psiInfo

Recupera información del sistema. Si phpSysInfo genera un error entonces se devuelve un array en 'errors'.

#### Parámetros

* `string` / `plugin` : Plugin a usar. Ver 'usr/phpsysinfo/drivers/phpsysinfo.ini'
* `string` / `filters` : Lista separada por comas de secciones a mostrar o no. Para mostrar todas las secciones pasar '', vacio (por defecto). Cada nombre de sección, sensible a mayusculas, puede ser: Vitals, Network, Hardware, Memory, Filesystems, Mbinfo, Upsinfo.'

#### Respuestas

* `array` / `errors` : Lista de errores.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiInfoRemote

Retrieve system information from remote Pharinix. If phpSysInfo get on error then return a array in 'errors'.

#### Parámetros

* `integer` / `hostid` : Local PSI Host ID.
* `string` / `plugin` : Plugin a usar. Ver 'usr/phpsysinfo/drivers/phpsysinfo.ini'
* `string` / `filters` : Lista separada por comas de secciones a mostrar o no. Para mostrar todas las secciones pasar '', vacio (por defecto). Cada nombre de sección, sensible a mayusculas, puede ser: Vitals, Network, Hardware, Memory, Filesystems, Mbinfo, Upsinfo.'

#### Respuestas

* `array` / `errors` : Lista de errores.

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiPingRemote

Do a ping to a remote host.

#### Parámetros

* `integer` / `hostid` : Local PSI Host ID.

#### Respuestas

* `integer` / `secs` : Query delay in seconds

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

### psiUpdateHost

Update a Pharinix host in host's list.

#### Parámetros

* `integer` / `id` : Host id.
* `string` / `title` : Host label.
* `string` / `url` : URL de host de Pharinix.
* `string` / `user` : Nombre de usuario.
* `string` / `pass` : Clave.

#### Permisos

* `Propietario`: root
* `Grupo`: phpsysinfo
* `Banderas`: Propietario: Grupo:Ejecutar Todos:

## Módulo 'User GUI'

###### Licencia: 'GNU GENERAL PUBLIC LICENSE Version 2, June 1991'

###### pharinix_mod_usergui versión 1.0, Copyright (c), 2015, Pedro Pelaez (aaaaa976@gmail.com)

Pharinix visual user management. [Ver más información.]( "Ver más información.")


Añade 8 comando(s):

### uauiAddUser

Show a add user form.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### uauiAdminUsers

Show a user management form.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### uauiEditMyAccount

Show a form to edit the current user.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### uauiEditUser

Show edit user form.

###### (Do a direct output to the client.)

#### Parámetros

* `integer` / `user` : User ID to edit.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### uauiGetCookies

Get server cookies content.

#### Respuestas

* `array` / `cookies` : Cookies content

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### uauiInstall

Install modulo requirements.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario:Leer,Escribir,Ejecutar Grupo:Leer, Todos:

### uauiLoginForm

Show login form.

###### (Do a direct output to the client.)

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar

### uauiNavLoginForm

Show login form to integrate in navbar.

#### Permisos

* `Propietario`: root
* `Grupo`: root
* `Banderas`: Propietario: Grupo: Todos:Ejecutar



Exported 196 commands by `commandHelpWikiExport` at 2016-12-22 11:59:48