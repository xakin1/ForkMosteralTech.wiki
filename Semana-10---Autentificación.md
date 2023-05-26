# Autentificación
Se han propuesto tres métodos de registrarse a la aplicación de los cuales se han implementado 2, a la falta de un backend que apoye la autentificación nativa.

## Google
Lo único que tenemos que destacar de esta forma de registro es que el token de autentificación se perderá una vez que se cierre la aplicación, aún así el usuario tendrá una opción para salir de su cuenta.

## Facebook
El token de Facebook al contrario que el de Google, se mantendrá el token hasta que el usuario expresamente cierre la sesión de facebook.

## Nativo
Registraremos contra firebase, pero también será necesario tenerlo guardado en nuestra propia base de datos