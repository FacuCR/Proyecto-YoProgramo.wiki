Se puede modificar la imagen backgruond de la seccion hero mendiante el formulario del componente editar-bg.
## Variables
* `archivo`: de tipo any, se le asigna los datos del **archivoCapturado**.
* `Previsualizacion`: de tipo string, mediante la funcion **extraerBase64** se le asigna los datos para poder visualizar el **archivoCapturado** en la vista.
* `archivoCapturado`: de tipo any, se captura el archivo cuando se ocurre un evento en el input del formulario.
* `enviando`: de tipo boolean, se le asigna true cuando el archivo es esta enviando.
* `mensaje`: de tipo string, para mostrar un mensaje de la respuesta de la solicitud a la base de datos.
## Funciones
* `onCancelarClick(): void`: salir del formulario.
* `openSnackBar(message: string, action = '')`:  abre un snackbar de angular material con el mensaje que recibe de parametro..
* `reloadPage(): void`: recarga la pagina.
* `capturarFile(event: any): any`: captura el archivo cuando sucede un evento en el input.
* `extraerBase64 = async ($event: any)`: obtiene los datos para leer del **archivoCapturado**.
* `onSubmit(): void`: envia el formulario.