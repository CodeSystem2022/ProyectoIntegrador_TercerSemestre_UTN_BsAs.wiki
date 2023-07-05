
![](C:\viviana\CURSOS\UTNSR)

 `SISTEMA DE VENTAS`  <br/>

Arquitectura del Sistema :  <br/>

LENGUAJE: Python  <br/>
BASE DE DATOS : Postgresql      bases de datos relacional<br/>
INTERFACE : Customtkinter . Biblioteca de interfaz de usuario para Python que se basa en Tkinter y proporciona widgets completamente personalizables.<br/>
<br/>
BASE DE DATOS :   VENTAS<br/>
Tablas:<br/>
clientes

    id_cliente integer NOT NULL GENERATED ALWAYS AS IDENTITY ( INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1 ),
    apellido character varying(40) COLLATE pg_catalog."default" NOT NULL,
    nombre character varying(40) COLLATE pg_catalog."default" NOT NULL,
    documento integer NOT NULL,
    email character varying(40) COLLATE pg_catalog."default" NOT NULL,
    descuento numeric(15,2),
    CONSTRAINT clientes_pkey PRIMARY KEY (id_cliente),
    CONSTRAINT clientes_documento_key UNIQUE (documento),
    CONSTRAINT clientes_email_key UNIQUE (email)

productos

    id_producto integer NOT NULL GENERATED ALWAYS AS IDENTITY ( INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1 ),
    marca character varying(40) COLLATE pg_catalog."default" NOT NULL,
    modelo character varying(40) COLLATE pg_catalog."default" NOT NULL,
    precio numeric(15,2) NOT NULL,
    stock numeric(6,0) NOT NULL,
    CONSTRAINT productos_pkey PRIMARY KEY (id_producto)

usuarios

    id_usuario integer NOT NULL GENERATED ALWAYS AS IDENTITY ( INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1 ),
    apellido character varying(40) COLLATE pg_catalog."default" NOT NULL,
    nombre character varying(40) COLLATE pg_catalog."default" NOT NULL,
    documento integer NOT NULL,
    porcentualcomision double precision,
    comision double precision,
    CONSTRAINT usuarios_pkey PRIMARY KEY (id_usuario),
    CONSTRAINT usuarios_documento_key UNIQUE (documento)

ventas

    id_venta integer NOT NULL GENERATED ALWAYS AS IDENTITY ( INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1 ),
    fecha_alta date,
    id_cliente integer NOT NULL,
    id_usuario integer NOT NULL,
    importe numeric(15,2),
    comision numeric(15,2),
    descuento numeric(15,2),
    CONSTRAINT ventas_pkey PRIMARY KEY (id_venta),
    CONSTRAINT fk_id_cliente FOREIGN KEY (id_cliente)
        REFERENCES public.clientes (id_cliente) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fk_id_usuario FOREIGN KEY (id_usuario)
        REFERENCES public.usuarios (id_usuario) MATCH SIMPLE
        ON UPDATE NO ACTION
    

ventas_items

    id_venta_item integer NOT NULL GENERATED ALWAYS AS IDENTITY ( INCREMENT 1 START 1 MINVALUE 1 MAXVALUE 2147483647 CACHE 1 ),
    id_venta integer,
    id_producto integer,
    cantidad numeric(10,0),
    precio_unitario numeric(15,2),
    CONSTRAINT ventas_items_pkey PRIMARY KEY (id_venta_item),
    CONSTRAINT fk_id_producto FOREIGN KEY (id_producto)
        REFERENCES public.productos (id_producto) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION,
    CONSTRAINT fk_id_venta FOREIGN KEY (id_venta)
        REFERENCES public.ventas (id_venta) MATCH SIMPLE
        ON UPDATE NO ACTION
        ON DELETE NO ACTION


MODULOS :  <br/>
1.Gestión de Productos  <br/>
  En este módulo se accede a la actualización de la mercadería. Permite agregar nuevos productos, eliminar o actualizar los datos de los ya existentes. <br/>

2.Gestión de Usuarios  <br/>
En este módulo se accede a la actualización de usuarios. Se accede a agregar , eliminar o actualizar los datos de los ya existentes.<br/>
3.Gestión de Clientes  <br/>
En este módulo se accede a la actualización de la tabla clientes. Se accede a agregar , eliminar o actualizar los datos de los ya existentes.<br/>
4.Facturación <br/>
En este módulo se registra la operatoria de la venta. 


Para desarrollar nuestra aplicación se utilizaron dos patrones de diseño.
Por un lado, MVC (model, view, controller), el cual distribuye las responsabilidades del código entre 3 elementos interconectados. 
Model, modelado de las clases, con sus respectivas propiedades. Responsable de manejar toda la data de la aplicación:
Componente central de este patrón de diseño, contiene toda la estructura dinámica de datos, independiente de la parte visual. 
En nuestro caso, utilizamos este elemento para representar cada tabla de la base de datos que utilizamos. 

View, interfaz grafica, todo lo que el usuario va a ver:
Muestra al usuario toda la información necesaria, con múltiples formas de hacerlo. Dependiendo como se comporte el usuario, llamará a la tercera parte (Controller) de este patron de diseño para que realice las acciones necesarias. Se ocupa de la lógica de la información para que esta llegue lo más limpia posible al controller, desligándolo de toda responsabilidad. 

Controller, el encargado de controlar todas las acciones del programa:
Este elemento del patrón, acepta las llamadas que se le hagan y las canaliza de acuerdo a la lógica programada, para devolver la información de la forma que necesite el Model o el View

Por otro lado, el patrón de diseño DAO, provee una interface abstracta para conectar con la base de datos, sin exponer en el resto del código todas las reglas de negocio que necesitemos para cumplir con lo requerido por el cliente. 
Mapea toda la información que se solicita o se envia hacia el sistema de persistencia que utilicemos, en nuestro caso, PostgreSQL. 

Las ventajas de utilizar estos patrones de diseño, es que toda la estructura del programa tiene su responsabilidad propia y acciones objetivas, sin interesarle como recibe o que se hace con los datos resultantes. Pudiendo de esta manera cambiar las reglas de negocio de forma independiente de acuerdo a requerimientos solicitados o actualizaciones.



En  factory se importo  los módulos necesarios, como sys y psycopg2, que se utilizan para manejar las conexiones con PostgreSQL.
Luego, se define una clase llamada ConnectionFactory, que sirve como una fábrica para crear y gestionar conexiones a la base de datos. Dentro de esta clase, se definen las variables estáticas que contienen la información de conexión, como el nombre de la base de datos, el usuario, la contraseña, el host y el puerto.
La clase ConnectionFactory tiene un método constructor _init_ que se llama cada vez que se crea una nueva conexión. En este método, se guarda la conexión en una lista listado_conexiones y se imprime un mensaje.
El método _str_ devuelve una representación en forma de cadena de la información de conexión.
El método estático chequearDB se utiliza una conexion con parametros de default para generar la base de datos ventas. Para ello, se establece una conexión con PostgreSQL utilizando los parámetros de conexión y se ejecuta una consulta para verificar la existencia de la base de datos. Si la base de datos no existe, se lee un archivo SQL llamado 'crear_base_de_datos.sql' que contiene los comandos necesarios para crear la base de datos. Estos comandos se ejecutan uno por uno y, finalmente, se cierra la conexión.
El método estático crear_tablas se utiliza para crear las tablas necesarias en la base de datos. Al igual que en el método anterior, se establece una conexión, se lee un archivo SQL llamado 'crear_tablas.sql' que contiene los comandos para crear las tablas, se ejecutan los comandos uno por uno y se cierra la conexión.
El método estático get_connection se utiliza para obtener una conexión a la base de datos. Recibe un argumento desde_donde que indica desde dónde se está solicitando la conexión. Dentro de este método, se crea y devuelve una conexión utilizando los parámetros de conexión.
En resumen, este código proporciona una fábrica de conexiones que permite verificar la existencia de una base de datos y crear las tablas necesarias en PostgreSQL. También proporciona un método para obtener una conexión a la base de datos cuando sea necesario. El programa solo realiza 6 conexiones, una para manejar los datos de cada tabla de la base de datos.


En el modulo Dao  se encuentran las clases: clienteDao, Producto Dao, UsuarioDao y venta Dao. al ser cada clase similares voy a explicar ClienteDao y cabe aclarar que.
Por cada clase dao se crea solo un objeto dao...

 Este código muestra una implementación de una clase ClienteDao que se encarga de interactuar con una base de datos para realizar operaciones relacionadas con la entidad Cliente. A continuación, se proporciona un resumen de las funciones principales de la clase:

_init_(self, con: ConnectionFactory): Es el constructor de la clase y recibe un objeto ConnectionFactory que se utiliza para establecer la conexión con la base de datos.

guardar(self, cliente: Cliente): Inserta un nuevo cliente en la base de datos. Utiliza una sentencia preparada para ejecutar una consulta INSERT en la tabla "clientes".

listar(self): Obtiene todos los clientes almacenados en la base de datos y los devuelve como una lista de objetos Cliente. Utiliza una sentencia SELECT para obtener los registros de la tabla "clientes" y los convierte en objetos Cliente.

eliminar(self, id_cliente: str): Elimina un cliente de la base de datos según su ID. Utiliza una sentencia DELETE para eliminar el registro correspondiente en la tabla "clientes".

actualizar(self, cliente: Cliente): Actualiza los datos de un cliente en la base de datos. Utiliza una sentencia UPDATE para modificar los valores de un registro en la tabla "clientes" según su ID.

buscar_por_id(self, id_cliente): Busca un cliente en la base de datos por su ID y devuelve un objeto Cliente con los datos encontrados. Utiliza una sentencia SELECT con una cláusula WHERE para buscar el registro en la tabla "clientes".

Cabe destacar que, en caso de producirse algún error durante la ejecución de las operaciones de la base de datos, se captura la excepción y se imprime un mensaje de error.


El modulo controller consta de las clases: ClienteController.py, productoController.py,usuarioController.py,ventaController.py y VentaItemController.py.
Dado que todas las clases son parecidas voy a tratar de  explicar la clase clienteController.py
Modulo controller- archivo ClienteController.py

El controller es el responsable de crear la conexión clientedao, se llama una sola vez a cliente controller.
 
Este código Python define una clase ClienteController que tiene cinco métodos: guardar, listar, actualizar, eliminar y buscar_por_id.
El método __init__ es el constructor de la clase y se encarga de inicializar la variable cliente_dao con una instancia de la clase ClienteDao.
La clase ClienteDao se importa desde el archivo dao/ClienteDao.py, mientras que la clase ConnectionFactory se importa desde el archivo factory/ConnectionFactory.py.
La clase Cliente se importa desde el archivo modelo/Cliente.py.
El método guardar recibe un objeto de la clase Cliente y lo guarda en la base de datos utilizando el método correspondiente de la instancia de la clase ClienteDao.
El método listar devuelve una lista con todos los clientes almacenados en la base de datos.
El método actualizar recibe un objeto de la clase Cliente y actualiza sus datos en la base de datos utilizando el método correspondiente de la instancia de la clase ClienteDao.
El método eliminar recibe un identificador de cliente y elimina el registro correspondiente en la base de datos utilizando el método correspondiente de la instancia de la clase ClienteDao.
El método buscar_por_id recibe un identificador de cliente y devuelve un objeto de la clase Cliente con los datos del cliente correspondiente en la base de datos.











