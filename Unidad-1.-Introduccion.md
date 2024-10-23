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

## La sentencia **SELECT**
La sentencia **SELECT** cuenta con 5 clausulas como se muestra en la siguiente imagen

![image](https://github.com/user-attachments/assets/d417316f-408e-4c66-b495-d33049062682)

En la version mas basica del SELECT seguido de este se escriben la o las columnas a mostra seguidas de la clausula FROM  y despues el nombre de la tabla. Cuando se quieren mostrar todas las columnas se usa ***** en lugar del nombre de cada columna.


Las clausulas **WHERE, ORDER BY, LIMIT** son opcionales.
* El SELECT siempre va a compañado del FROM 
* la clausula WHERE es usada para **filtrar** las filas mostradas, de tal manera que solo se muestre las filas que cumplen con la condicion del WHERE.
El  WHERE consta de una o mas **expresiones booleanas**.
* La clausula ORDER BY, nos va a ordenar los resultados de acuerdo al criterio  escrito.
* La clausula LIMIT nos va a delimitar al numero que se indique en el.

## Ejemplos
El siguiente select nos muestra todos los datos de la tabla **invoices**

**SELECT * FROM invoices;**

El siguiente select no muestra  tres columnas seguidas del invoice_total ordenando de forma desendente por esa columna de la misma tabla **invoices**

**SELECT invoice_number, invoice_date, invoice_total FROM invoices ORDER BY invoice_total DESC;**



## Ejercicios

1. Mostrar todas las columnas de la tabla **customers**
2. Mostrar ahora el nombre, el apellido paterno y el telefono
3. Mostrar ahora el nombre, el apellido paterno y el telefono y ordenar por nombre
4. Mostrar ahora el nombre, el apellido paterno y el telefono y ordenar por nombre, limitar a los primeros 5  de la busqueda,



````
select * from customers;

select customer_first_name, 
       customer_last_name, customer_phone
	   from customers;

select customer_first_name, 
       customer_last_name, customer_phone
	   from customers order by customer_first_name;
select customer_first_name, 
       customer_last_name, customer_phone
	   from customers order by customer_first_name limit 5;

````

## Operaciones basicas con SELECT

Se pueden realizar algunas operaciones basicas con la sentencie SELECT, como por ejemplo sumatorias de columnas como en el siguiente ejemplo.

   **SELECT payment_total + credit_total, invoice_date from invoices;**

Por la salida que obtenemos en el  encabezado de la columna aparece cada nombe de columna  unidas con el nombre del signo *+*, esto resulta poco practico, por ello se usa un alias anteponiendo la clausula **AS**,  que se coloca inmediatamente despues de la declaracion de las columnas a sumar y la clausula **AS**, como se muestra a continuacion.

**SELECT payment_total + credit_total AS suma_total, invoice_date from invoices;**


![image](https://github.com/user-attachments/assets/da2ffd91-5c40-441c-a0d0-9d34a4cdd5dd)

Como observas en el enbacezado  ya se muestra en el titulo de la columna **suma_total**, no podemos poner **Suma total** porque no se acepta espacios en un nombre, sin embargo podemos ponerlo entre comillas dobles si deseamos que aparezca un titulo con dos o mas palabras , como se muestra a continuacion.

**SELECT payment_total + credit_total AS " Suma Total a pagar", invoice_date from invoices;**

**Nota**: Se puede usar el alias con la palabra **AS** para cualquier columa si es que deseamos cambiar el nombre que se muestre  en la ejecucion del SELECT.

Las operaciones aritmeticas que pueden hacerse entre las las columnas se realizan  de acuerdo a la siguiente tabla de presedencia aritmetica.

![image](https://github.com/user-attachments/assets/89a449b0-5299-444e-a89f-4f584baac0f7)

En el siguiente ejemplo se muestra claramente la presedencial de operaciones.
````
SELECT invoice_id, invoice_id+7*3 AS "producto primero", (invoice_id+7)*3 as "Primero suma" from invoices;**
````
La salida es la iguiente

![image](https://github.com/user-attachments/assets/7796ee43-3fce-4bfc-bce1-807341a57c2e)

## Comando **CONCAT**













