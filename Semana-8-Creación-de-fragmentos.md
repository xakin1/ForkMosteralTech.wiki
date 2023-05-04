# LoginActivity
Actividad relacionada con el login en la aplicación. Esta compuesta por diferentes campos de texto y un botón. Este botón detectara si tienes o no una cuenta y según esto te llevara a la actividad de registro o a la actividad del menú principal (Activity).

![Login](https://user-images.githubusercontent.com/43583094/236304859-708055ba-4084-408f-9bba-28c4d1c5cac6.png)


El diagrama quedaría asi:


![Login drawio](https://user-images.githubusercontent.com/36851786/228917170-4e7b72ed-43f1-4716-b7f0-c615882410d1.png)


# RegisterActivity
La actividad de registro tendrá los diferentes campos necesarios para crear el usuario, y un botón de registro y otro para cancelar. El primer botón nos llevara a la actividad llamada Activity (Menu principal), y el segundo a la actividad Login_Activity.

![RegisterScreen](https://user-images.githubusercontent.com/36851786/228917620-458d975b-f78f-4264-aee2-a6541b86920b.PNG)

El diagrama quedaría asi:


![Register drawio](https://user-images.githubusercontent.com/36851786/228918587-ff9fc4c0-b4e9-4440-bb75-9175e7de8d52.png)


# Main Activity
Principal actividad de la aplicación, será la encargada de cargar las principales vistas (fragmentos que después detallaremos) mediante un bottomNavigationView.


![Diagrama sin título-Página-3 drawio(2)](https://user-images.githubusercontent.com/43583094/233475007-0f8a8b6e-035f-4b09-8cfb-d095c55a7110.png)



En este componente podemos distinguir 4 botones: Home, Favorites, AddProduct, Profile. Cada uno de estos botones lanzará un proceso que provocará que el Frame_layout se reemplace por el fragmento que más nos interese en cada momento. A continuación pasaremos a explicar cada una de estas pantallas con más detenimiento. Antes de nada conviene decir que al pulsar cada uno de estos botones provocará que el fragmento previo se destruya, “impidiendo” volver al usuario a él.

![Diagrama sin título drawio(4)](https://user-images.githubusercontent.com/43583094/228880331-57c60f17-9c1a-4df6-af81-9a1ebad40506.png)

# ToolBarActivity
La mayoría de las pantallas extenderá de esta actividad y nos ahorra ciertas cuestiones como el evitar que cada pantalla en la que queremos un botón para atrás implemente su propio método para volver atrás. Esta pantalla carga un  fragmento de un searchView que aplicará la búsqueda de elementos en la actividad que nos encontremos

# Home
Este fragmento mostrará los productos destacados de la aplicación así como también se ocupará de filtrarlos. En él podemos distinguir tres tipos de componentes distintos.

**RecicleView**: Encargada de cargar los productos principales.Un puntos a destacar de este componente es que tal como está ahora mismo tendría que cargar todos los productos a la vez, ya que como está envuelto en un NestedScrollView el wrap_content necesita la altura para completar el **recycleview**, cada vez que abramos el fragmento. Esto puede resultar en un mal rendimiento si tenemos muchos productos.

Cada uno de estos productos que cargamos en esta “vista” es clickable. Al pulsar en cualquiera de estos fragmentos nos conducirá a una actividad nueva denominada ProductDetail, la cual, como su propio nombre indica, será la encargada de mostrarnos el detalle del producto seleccionado. Cabe destacar que activity entraria en pausa y se añadiría a la lista back stack.

**Filtros**: Los filtros no son nada más que botones que al pulsarlos se aplica un filtro por categoría a todos los productos.

**SearchView**: Barra de búsqueda, por el momento lo que hace es que al teclear una letra filtrará los productos que se cargan en el recycleView, la clave por la cual filtramos en estos momentos es por el nombre del producto, aunque en un futuro pueda ser interesante ampliar este filtro.

# ShowXXXActivity
Es una actividad que cargará los productos del departamento seleccionado en la pantalla de home, su funcionamiento sería el mismo que el de este fragmento, bajo la salvedad de que solo tendremos un único filtro que, al pulsarlo, nos llevará a una nueva actividad. Esta actividad sería XXXFilter y tendremos distintos filtros dependiendo del departamento. Para salir de esta pantalla tienes dos formas, volviendo para atrás o dandole al botón de aplicar filtro. Al darle al botón de quitaremos de la backStack el ShowXXXActivity anterior y cargaremos uno nuevo pasandole los filtros que el usuario haya seleccionado

![ShowXXX](https://user-images.githubusercontent.com/43583094/236304587-532712c2-3ab3-4a7d-a6c9-508b8bfbbdaf.png)


 # Profile
Fragmento encargado de mostrar información básica del usuario así como de mostrar que transacciones hizo (comprar, vender, devolver …) así como los productos que tiene (productos que haya registrado el manualmente o adquirido a través de la página)

![Diagrama sin título drawio(2)](https://user-images.githubusercontent.com/43583094/228880632-a26a8df9-9956-4ebc-b88e-2600e17f976d.png)

Como podemos ver en las imagenes esta pantalla se divide en tres fragmento, un primer fragmento donde mostramos información relevante del usuario registrado, otra parte donde podemos ver los productos o las transacciones. Pulsar cualquiera de los botones provocará que se cargue cualquiera de los fragmentos correspondientes, en este caso concreto al pulsar products cargaremos el fragmento fragment_profile_products, en su interior vemos, al igual que en la pantalla principal, un recycleView que cargar todos los producto, de igual forma veremos que al pulsar cualquier producto lanzaremos la actividad ProductDetail. Activity mientras tanto quedaría en estado de pausa y sería añadida a la pila “back stack”.

Por otro lado las transacciones son una lista de cardView que lo que tienen son textos con enlaces clickables, de momento solo al pulsar ObjetoX te llevará a la vista detalle siguiendo los pasos descritos anteriormente.
![Diagrama sin título drawio(3)](https://user-images.githubusercontent.com/43583094/228880699-9372062d-9a74-481f-b8bf-ca510c0dddc6.png)

# Favorites

Fragmento encargado de mostrar una lista con los articulos favoritos del usuario. Muestra información de cada objeto como el nombre del objeto y su propietario. Para la lista usara un recyvleView, el cual esta explicado anteriormente.

![FavoritesScreen](https://user-images.githubusercontent.com/36851786/228933028-80bc1276-b814-47a4-b9bb-7b0198d58dbd.PNG)

El diagrama quedaría de la siguiente forma:

![Favorites drawio](https://user-images.githubusercontent.com/36851786/228935791-e2a8a0f6-4189-4137-91cb-7209d6fd0e72.png)

# Product Detail
En este fragmento perteneciente al mainActivity le permite al usuario subir un producto a la plataforma, la mayoría de los campos son simplemente texto aunque también incluimos la opción de poder añadir fotos (limitados a un máximo de 8 fotos por producto).

![Addproduct](https://user-images.githubusercontent.com/43583094/236307401-231eb5cf-624d-4cf3-a124-04bc65e8e91a.png)

# Product Detail
En esta pantalla podremos acceder a la información de un producto (más imágenes, transacciones del producto y una forma de comprar el producto), también tiene un botón que te permite añadir el objeto a tu colección de favoritos. 

![ProductDetail](https://user-images.githubusercontent.com/43583094/236306747-20430f17-a9b3-421d-8200-bad5ed7ca5f9.png)

