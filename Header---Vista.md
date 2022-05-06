En esta seccion se encuentra el menu, el cual es un menu ubicado en el costado izquierdo del documento, tambien se encuentran el logo y el boton de inicio de sesion.

***

## Variables
* `authenticated`: de tipo boolean para saber si el usario se encuentra autentificado o no. Segun su valor se podran acceder o no a funcionalidades adiconales del portfolio.

* `screenXl`: de tipo boolean para saber si el tamaño de la pantalla es >= 1200. Segun su valor el boton de inicio estara en el header o en el menu mobile.

* `menuAbierto`: de tipo boolean que cambia su valor luego de clickear en el boton del menu mobile. Segun su valor se mostrara o no el menu mobile.

* `currentActiveMenuItem`: de tipo number para saber en que seccion del documento se encuentra el usuario. Cambia el color de los iconos del menu activando el de la seccion activa actualmente segun su numero.

* `heroOffset, aboutOffset, habOffset, portfolioOffset ,contactoOffset`: de tipo number para obtener el offsetTop de cada seccion asi poder calcular cual es el currentActiveMenuItem.

* `winInnerWidth`: de tipo number para obtener el valor de la pantalla y luego saber si screenXl es true o false.

* `nombre`: de tipo string, asigna el nombre de la persona del portfolio el cual luego mediate un pipe personalizado obtiene sus iniciales y lo muestra como logo en la vista.

## Funciones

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

## Imagenes de la vista

* **Logo**

  ![logo](https://user-images.githubusercontent.com/48571169/167219626-0cfe170e-00a2-40e6-b3b0-93594cc43fb9.jpg)

* **Boton de inicio de sesion o cerra sesion**
  1. ![iniciar sesion](https://user-images.githubusercontent.com/48571169/167220129-cecbc5ca-5482-427d-b81b-a6ca4cae8a95.jpg)

  2. ![cerrar sesion](https://user-images.githubusercontent.com/48571169/167220146-1a04b300-e143-4933-a0d1-17e6e756e7c1.jpg)

* **Menu - Escritorio**
  1. Menu base
    
      ![menu](https://user-images.githubusercontent.com/48571169/167220360-a308ae16-9223-4daf-b9cf-1b694fbce1f4.jpg)

  2. Menu en una seccion de la vista

      ![menu active](https://user-images.githubusercontent.com/48571169/167220550-ea65ad7f-5867-4ed0-9425-a24a3a21fb12.jpg)

  3. Menu Hover

      ![menu hover](https://user-images.githubusercontent.com/48571169/167220670-5733f153-7373-4293-bd02-9d12a4f4eca7.jpg)

 * **Menu - Mobile**
   1. Menu desactivado
      
      ![menu mobile](https://user-images.githubusercontent.com/48571169/167221879-3a927e44-81dc-4115-8543-226bd16be73b.jpg)

   2. Menu activo
      
      ![menu mobile active](https://user-images.githubusercontent.com/48571169/167221904-f56d827a-d354-4897-9342-63a9e52ce316.jpg)



