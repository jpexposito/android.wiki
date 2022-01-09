<div align="justify">

<div align="center">
  <img width="500px" src="https://i.blogs.es/ea1229/newproyect/1366_2000.jpg">
</div>

</br>

Un diseño define la estructura de una interfaz de usuario en tu aplicación, por ejemplo. Todos los elementos del diseño se crean usando una jerarquía de objetos __View__ y __ViewGroup__. Una __View__ suele mostrar un elemento que el usuario puede ver y con el que puede interactuar. En cambio, un __ViewGroup__ es un contenedor invisible que define la estructura de diseño de _View_ y otros objetos _ViewGroup_.

<div align="center">
  <img width="500px" src="https://developer.android.com/images/viewgroup_2x.png?hl=es-419">
</div>

</br>

Los objetos __View__ se denominan __"widgets"__ y pueden ser una de muchas subclases, como _Button_ o _TextView_. Los objetos __ViewGroup__ se denominan _"diseños"_ y pueden ser uno de los muchos tipos que proporcionan una estructura de diseño diferente, como __LinearLayout__ o __ConstraintLayout__ .

Puedes declarar un diseño de dos maneras:
- Declarar elementos de la __IU en XML__. Android proporciona un vocabulario XML simple que coincide con las clases y subclases de vistas, como las que se usan para widgets y diseños.
También puedes utilizar la función editor de diseño de Android Studio para crear tu diseño XML mediante una interfaz de arrastrar y soltar.
- Crear una instancia de elementos de diseño durante el tiempo de ejecución. Tu aplicación puede crear objetos __View y ViewGroup__ _(y manipular sus propiedades)_ de forma programática.
___Declarar tu IU en XML te permite separar la presentación de tu app del código que controla su comportamiento___. El uso de archivos XML también facilita la creación de distintos diseños para diferentes tamaños de pantalla y orientaciones. ___[Consulta las buenas prácticas](Buenas-prácticas-en-Android)___.

</br>

## Trabajando con la vistas

  Cada archivo de diseño debe contener exactamente un elemento raíz, que debe ser un objeto View o ViewGroup. Una vez que hayas definido el elemento raíz, puedes agregar widgets u objetos de diseño adicionales como elementos secundarios para crear gradualmente una jerarquía de vistas que defina el diseño.

  Por ejemplo, a continuación se muestra un diseño XML que usa un __LinearLayout__ vertical para incluir una __TextView__ y un __Button__:

  ```xml
  <?xml version="1.0" encoding="utf-8"?>
  <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:orientation="vertical" >
      <TextView android:id="@+id/text"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="Hello, I am a TextView" />
      <Button android:id="@+id/button"
              android:layout_width="wrap_content"
              android:layout_height="wrap_content"
              android:text="Hello, I am a Button" />
  </LinearLayout>
  ```

## Carga de recursos del XML

  Debes cargar el recurso de diseño desde el código de tu aplicación. La implementación de devolución de llamada al método __onCreate()__ en el __activity__ que tenga relacionado. Para eso, llama a __setContentView()__ pasando la referencia a tu recurso de diseño en forma de ___R.layout.layout_file_name___.

  Por ejemplo, si tu diseño XML se guarda como __main_layout.xml__, los cargarás para tu actividad de la siguiente manera:

  ```java
  public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main_layout);
  }
  ```

## Identificador de elementos

Cualquier objeto __View__ puede tener un __ID__ entero asociado para identificarse de forma única dentro del árbol. _Cuando se compila la aplicación, se hace referencia a este ID como un número entero, pero normalmente se asigna el ID en el archivo XML de diseño como una string del atributo id_. 

El patrón será el siguiente:

```xml
android:id="@+id/my_button"
```

_Veamos un ejemplo_. Supongamos que deseamos declarar un elemento __Button__.

```xml
<Button android:id="@+id/my_button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="@string/my_button_text"/>
```

Este elemento tiene como identificador único __@+id/my_button__. 

La carga de este elemento será como sigue:

```java
Button myButton = (Button) findViewById(R.id.my_button);
```

## Diseños comunes

  Cada subclase de la clase __ViewGroup__ proporciona una manera única de mostrar las vistas que anidas en ella. A continuación, se muestran algunos de los tipos de diseño más comunes integrados en la plataforma Android.

  Diseño Lineal  | Objeto RelativeLayout | Vista Web
------------- | ------------- | -------------
<img width="200px" src="https://developer.android.com/images/ui/linearlayout-small.png?hl=es-419"> | <img width="200px" src="https://developer.android.com/images/ui/relativelayout-small.png?hl=es-419"> | <img width="200px" src="https://developer.android.com/images/ui/webview-small.png?hl=es-419">
Un diseño que organiza sus elementos secundarios en una sola fila horizontal o vertical. Si la longitud de la ventana supera la de la pantalla, crea una barra de desplazamiento. | e permite especificar la ubicación de los objetos secundarios en función de ellos mismos (el objeto secundario A a la izquierda del objeto secundario B) o en función del elemento primario (alineado con la parte superior del elemento primario). |  Muestra páginas web.

El resto de layouts y los que están relacionados con datos son los siguiente:

  <div align="center">
    <img src="https://data-flair.training/blogs/wp-content/uploads/sites/2/2020/05/types-of-android-Layouts.jpg">
  </div>

## Carga de datos en Layouts

  Puedes completar una AdapterView, como ListView o GridView, enlazando la instancia AdapterView con un Adapter, que recupera datos de una fuente externa y crea una View que representa cada entrada de datos.

  Android proporciona varias subclases de Adapter que resultan útiles para recuperar diferentes tipos de datos y generar vistas para una AdapterView. El adaptador más común es el siguiente.

### ArrayAdapter

  Usa este adaptador cuando la fuente de datos sea un arreglo. De forma predeterminada, ArrayAdapter crea una vista para cada elemento de arreglo llamando a toString() en cada elemento y disponiendo los contenidos en una __TextView__.
  Por ejemplo, si hay un arreglo de strings que deseas mostrar en una ListView, inicializa un nuevo ArrayAdapter usando un constructor para especificar el diseño de cada string y el arreglo de strings:

  ```java
  ArrayAdapter<String> adapter = new ArrayAdapter<String>(this,
        android.R.layout.simple_list_item_1, myStringArray);
  ```

  Los argumentos para este constructor son los siguientes:
  - El __Context__ de tu app.
  - El diseño que contiene una __TextView__ para cada string del arreglo.
  - El __arreglo__ de strings.
  Luego, simplemente llama a __setAdapter()__ en tu __ListView__:

  ```java
  ListView listView = (ListView) findViewById(R.id.listview);
listView.setAdapter(adapter);
  ```

### Manejar el onClic()

  Puedes responder a eventos de clic en cada elemento de una AdapterView al implementar la interfaz __AdapterView.OnItemClickListener__. Por ejemplo:

  ```java
  // Create a message handling object as an anonymous class.
private OnItemClickListener messageClickedHandler = new OnItemClickListener() {
    public void onItemClick(AdapterView parent, View v, int position, long id) {
        // Do something in response to the click
    }
};

listView.setOnItemClickListener(messageClickedHandler);
  ```

## Referencias
- [Declaración y trabajo con layouts](https://developer.android.com/guide/topics/ui/declaring-layout?hl=es-419).

</div>

## Referencias
- [Declaración y trabajo con Layouts](https://developer.android.com/guide/topics/ui/declaring-layout?hl=es-419).