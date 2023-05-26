
# Diagrama de comunicación entre fragmentos y actividades

![Diagramas varios-Interacción entre actividades drawio (1)](https://github.com/xakin1/ForkMosteralTech/assets/43583094/6bf97779-3e96-4f38-b1e7-673ffd8a66c4)


Como podemos ver en el esquema tendremos 7 actividades diferentes (ya que showXXXActivity la contaremos como una solo pues simplemente son implementaciones de BaseProductActivity). También mencionar que con el fin de no "ensuciar" el diagrama no se ha añadido la actividad ActionBar, la cual está presente en todas las actividades, es la responsable de mostrar la action bar personalizada en cada una de las actividades.

## ActionBar activity
Cabecera que aparecerá en la mayoría de las actividades, tendrá ciertas variaciones entre pantallas (en alguna mostrará un searchView y una flecha para atrás, en alguno sola la flecha,...).

## Login activity

Entrada principal a nuestra aplicación, le pediremos al usuario que ponga sus credenciales (tendrá la opción de logearse con google o facebook), en caso de que no tenga una cuenta con la que registrarse podrá crear una nueva cuenta, llamando así a RegisterActivity, tanto como si la crea como no, volveremos a enviar al usuario a la pantalla de login. En caso de que tengamos un token del usuario almacenado, pasaremos igualmente por esta actividad aunque la aplicación será la que, de forma automática, redirija al usuario hacia la pantalla principal de la aplicación.

## Main activity
Actividad más importante del sistema que dará acceso a las principales funciones de nuestra aplicación. Tendremos un menú, que nos permitirá rotar entre cuatro fragmentos: HomeFragment, FavFragment, AddFragment, ProfileFragment. Para no cargar una nueva instancia cada vez que se sale de un fragmento y se vuelve a seleccionar el mismo haremos uso del supportFragmentManager para ver que fragmentos están ya creados y no volver a cargarlos otra vez.

### Fav Fragment
Fragmento en el que listará los objetos favoritos del usuari..

### AddProduct Fragment
Este fragmento le permitirá al usuario cargar un producto en la aplicación, podrás poner los datos que se crean oportunas de un producto así como añadir hasta 8 imágenes de este.

### Profile Fragment
Mostrará la información básica del usuario (Nombre, comprar y ventas) y será la responsable de cargar otros dos fragmentos, ProductsProfileFragment , el cual tendrá que registrar todos los objetos que el usuario posee, esta información puede llegar de addproduct o de ProductDetailActivity; TransactionProfileFragment el cual tiene que registrar las transacciones que realizó este usuari. También te redirigirá a una actividad DetailProfile el cual mostraremos información adicional y métodos de des-loguearse

### Home fragment
Cargará los productos destacados, este fragmento podrá llamar o bien a productDetailActivity, haciendo click sobre un producto, o bien a FiltersActivity, haciendo click sobre algún filtro

## ProductDetail activity
Cargará toda la información que se posee del producto. Desde esta pantalla podremos comprar el producto (redirigiremos a la página de donde procede el producto para realizar la venta)y darle a favorito al producto. También podrás ver el perfil del propietario del producto.

##BaseProductActivity
Debido a que las actividades encargadas de mostrar las subcategorías van a ser tan semejantes entre ellas, hemos creado esta clase abstracta que contendrá y hará las llamadas comunes a las categorías.

## ShowXXXActivity
Página similar al homeFragment, esta actividad cargará una actividad filtros (esta actividad dependerá del departamento escogido en homeFragment), En esta segunda actividad el usuario configurará unos filtros que se le pasarán de vuelta a la ShowXXXActivity .

## ProfileActivity
Es una pantalla muy similar a la del perfil que hay dentro de la main activity pero con menos datos, por ejemplo no podrás ver los detalles avanzados de otros usuarios