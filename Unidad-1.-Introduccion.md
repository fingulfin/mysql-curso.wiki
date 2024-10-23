# Introduccion

En esta capitulo vamos a instalar el esquema de ejemplo de la base de datos, con el vamos a trabajar la mayoria de los ejercicios de este curso.

**Ejercicio 1**
Instalar el esquema de base de datos que usaremos en el curso: [archivo para crear el esquema](https://github.com/fingulfin/mysql-curso/blob/main/CREAR_ESQUEMA.sql).

Si en algun momento quieres borrar el esquema  descargar el [archivo para borrar el esquema](https://github.com/fingulfin/mysql-curso/blob/main/BORRAR_ESQUEMA_EJEMPLO.sql) y puedes borrar el esquema en cualquier mmomento y volverlo a reinstalar.


**Ejercicio 2**
Vamos a comprobar que se haya instalado el equema de forma correcta para ellos vas a ejecutar la siguiente sentencia SQL para verficiar las tablas generadas. Para ello crear un arquivo sql en **MySQL Workbench** y guardalo como **Unidad 1** y ejecuta el siguiente comando.
````
explain customers2;
describe customers2;
select * from customers2;

describe customers;
select * from customers;

describe items;
select * from items;



````
Se deben mostrar las tablas  y los datos que tienen. Las sentencias **explain** y **describe** son equivalentes, puedes usar una u otra. Para tener informacion de alguna sentencia SQL puedes consultar [el manual oficial](https://dev.mysql.com/doc/refman/8.4/en/) .



