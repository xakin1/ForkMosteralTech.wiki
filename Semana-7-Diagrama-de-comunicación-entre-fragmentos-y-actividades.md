
# Diagrama de comunicación entre fragmentos y actividades

![Diagramas varios-Interacción entre actividades drawio](https://user-images.githubusercontent.com/43583094/236303598-2a6f437b-2ba6-4f2c-aeee-a9dc760aad0e.png)

Como podemos ver en el esquema tendremos 4 actividad: La de registrarse en la aplicación, la principal (la cual contendrá las principales pantallas de la aplicación), la del detalle de un producto y una que se cargará una vez que se haya seleccionado en el departamento correspondiente sobre el cual quieres realizar una compra. Ahora pasaremos a explicar detalladamente que llamadas hará cada una de estas actividades.

## ActionBar activity
Cabecera que aparecerá en la mayoría de las actividades, tendrá ciertas variaciones entre pantallas (en alguna mostrará un searchView y una flecha para atrás, en alguno sola la flecha,...).
## Login activity

Entrada principal a nuestra aplicación, le pediremos al usuario que ponga sus credenciales (tendrá la opción de logearse con google o facebook), en caso de que no tenga una cuenta con la que registrarse podrá crear una nueva cuenta, llamando así a RegisterActivity, tanto como si la crea como no, volveremos a enviar al usuario a la pantalla de login.

## Main activity
Actividad más importante del sistema que dará acceso a las principales funciones de nuestra aplicación. Tendremos un menú (cargado en el xml de la actividad), que nos permitirá rotar entre cuatro fragmentos: HomeFragment, FavFragment, AddFragment, ProfileFragment. Para no cargar una nueva instancia cada vez que se sale de un fragmento y se vuelve a seleccionar el mismo haremos uso del supportFragmentManager para ver que fragmentos están ya creados y no volver a cargarlos otra vez.

### Fav Fragment
Fragmento en el que listará los objetos favoritos del usuario, este fragmento tiene que estar "atento" a que el usuario le de favorito a un producto para mostrarlo aquí, la única pantalla que le puede pasar esta información será desde la actividad productDetail.

### AddProduct Fragment
Este fragmento le permitirá al usuario cargar un producto en la aplicación, una vez añadido este producto tendrá que poder ser visible desde ProductsProfileFragment así como también tiene que quedar registrada la transacción en "TransactionProfileFragment"

### Profile Fragment
Mostrará la información básica del usuario (Nombre, localización, comprar y ventas) y será la responsable de cargar otros dos fragmentos, ProductsProfileFragment , el cual tendrá que registrar todos los objetos que el usuario posee, esta información puede llegar de addproduct o de ProductDetailActivity; TransactionProfileFragment el cual tiene que registrar las transacciones que realizó este usuario donde tendrá que estar atento a  addproduct o de ProductDetailActivity. También te redirigirá a una actividad DetailProfile el cual mostraremos información adicional y métodos de des-loguearse

### Home fragment
Cargará los productos destacados, este fragmento podrá llamar o bien a productDetailActivity, haciendo click sobre un producto, o bien a FiltersActivity, haciendo click sobre algún filtro

## ProductDetail activity
Cargará toda la información que se posee del producto (incluido las transacciones que ha sufrido hasta el momento en nuestra blockChain). Desde esta pantalla podremos comprar el producto (redirigiremos a la página de donde procede el producto para realizar la venta)y darle a favorito al producto.

## ShowXXXActivity
Página similar al homeFragment, esta actividad cargará una actividad filtros (esta actividad dependerá del departamento escogido en homeFragment), En esta segunda actividad el usuario configurará unos filtros que se le pasarán de vuelta a la ShowXXXActivity .

## ProfileActivity
Es una pantalla muy similar a la del perfil que hay dentro de la main activity pero con menos datos, por ejemplo no podrás ver los detalles avanzados de otros usuarios