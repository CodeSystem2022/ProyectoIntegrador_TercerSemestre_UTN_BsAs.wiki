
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










