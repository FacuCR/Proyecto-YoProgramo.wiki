En esta seccion se encuentra el menu, el cual es un menu ubicado en el costado izquierdo del documento, tambien se encuentran el logo y el boton de inicio de sesion.

***

### Variables
* `authenticated`: de tipo boolean para saber si el usario se encuentra autentificado o no. Segun su valor se podran acceder o no a funcionalidades adiconales del portfolio.

* `screenXl`: de tipo boolean para saber si el tamaño de la pantalla es >= 1200. Segun su valor el boton de inicio estara en el header o en el menu mobile.

* `menuAbierto`: de tipo boolean que cambia su valor luego de clickear en el boton del menu mobile. Segun su valor se mostrara o no el menu mobile.

* `currentActiveMenuItem`: de tipo number para saber en que seccion del documento se encuentra el usuario. Cambia el color de los iconos del menu activando el de la seccion activa actualmente segun su numero.

* `heroOffset, aboutOffset, habOffset, portfolioOffset ,contactoOffset`: de tipo number para obtener el offsetTop de cada seccion asi poder calcular cual es el currentActiveMenuItem.

* `winInnerWidth`: de tipo number para obtener el valor de la pantalla y luego saber si screenXl es true o false.

* `nombre`: de tipo string, es para guardar el nombre de la persona del portfolio.

### Funciones

* `onResize()`: comprueba que valor debe tener **screenXl** cada vez que se redimensiona la pantalla.

* `activarMobileNav()`: cambia el valor de menuAbierto cada vez que es llamada.

* `getElementConId(elementId: string): HTMLElement`: devuelve una referencia al elemento por su ID del documento.

* `ifScreenXl(windowInnerWidth: number)`: asigna el valor de **screenXl** segun si **winInnerWidth**  >= 1200.

* `ifWindowEstaEntre(
    windowPageYOffset: number,
    elementoDeArriba: number,
    elementoDeAbajo?: number
  ): boolean`: devuelve verdadero si la pantalla se encuentra entre los dos elementos.

* `onClickSignout(): void`: libera el token storage para desloguear al usuario.

* `isAuthenticated(): void`: checkea si el usuario esta autenticado.

* `openSnackBar(message: string, action = '')`: abre un snackbar de angular material con el mensaje que recibe de parametro.