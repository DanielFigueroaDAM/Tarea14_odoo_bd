# TAREA 14 – Consultas SQL en Odoo con PgAdmin

Este proyecto recoge una serie de ejercicios prácticos realizados sobre una base de datos de Odoo utilizando PgAdmin. Se incluyen capturas de pantalla que demuestran la ejecución de cada apartado.

## Inicio del entorno

Antes de comenzar con las consultas, se muestra que el entorno está correctamente configurado y conectado:

![OdooInicio.png](./OdooInicio.png) Inicio de sesión y conexión con la base de datos Odoo.
![CorriendoCorrectamente.png](./CorriendoCorrectamente.png): Verificación de que el entorno está operativo.

## Apartado 1 – Creación de tabla EmpresasFCT

Se crea una tabla personalizada llamada `EmpresasFCT`

![Ver imagen](./creadaTablaEmpresa.png)

## Apartado 2 – Inserción de registros

Se insertan 5 registros inventados en la tabla `EmpresasFCT` mediante sentencias SQL.

![Ver imagen](./insertadosLosAlumnos.png)

## Apartado 3 – Consulta ordenada por fecha

Se realiza una consulta que muestra todos los datos de `EmpresasFCT`, ordenados por `fechaContacto` de forma descendente (más reciente primero).

![Ver imagen](./SelectOrdenadosFecha.png)

## Apartado 4 – Listado de contactos filtrados


![Ver imagen](./selectDeContactos.png)

## Apartado 5 – Reembolsos de proveedores


![Ver imagen](./ConsultaTablasFacturas.png)

## Apartado 6 – Clientes con más de dos facturas



![Ver imagen](./listadoEmpresasClientes.png)

## Apartado 7 – Actualización de correos


![Ver imagen](./update.png)

## Archivo de configuración

También se incluye el archivo `docker-compose.yml` para levantar el entorno si es necesario.


