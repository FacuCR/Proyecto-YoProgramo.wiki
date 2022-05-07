Desde aqui se muestra el formulario que edita el nombre, apellido y ocupacion del usuario.

## Variables

* `apellidoActual`: de tipo string, se le asigna el apellido actual del usuario.
* `nombreActual`: de tipo string, se le asigna el nombre actual del usuario.
* `ocupacionActual`:de tipo string, se le asigna la ocupacion actual del usuario.
* `isInvalido`: de tipo boolean, para determinar si el formulario es invalido o no.

## Funciones

* `onSubmit(): void`: envia los datos del formulario.
* `onCancelarClick(): void`: salir del formulario.
* `openSnackBar(message: string, action = '')`: abre un snackbar de angular material con el mensaje que recibe de parametro.
* `reloadPage(): void`: recarga la pagina.