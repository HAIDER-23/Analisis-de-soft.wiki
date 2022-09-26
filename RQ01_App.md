### Autenticar usuario 
## Identificación
| Campo| Información|
| -----| ---- |
| Autor | Haider Carrascal - 26/09/2022 |
| Nombre | Autenticar usuario |
| Descripción | El sistema permite al usuario ingresar |
| Datos entrada| nombre, numero de cedula |
| Datos salida| N/A |
| Actor | administrador |
| Requerimiento  base  |
| Precondiciones  | El usuario esta registrado en el sistema|
| Postcondiciones | N/A |
| Mockup| ![mockupInciarsesion]("C:\Users\haiid\OneDrive\Escritorio\Presentación1.png")

## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. Registrar los datos entrada |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |
| | 4. Validar que la fecha de nacimiento menor a hoy|
| | 5. Validar la fecha de cita sea mayor a hoy|
| | 6. Validar el tipo de fecha según la edad
## Excepciones

| Paso | Solución|
| -----| ---- |
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
|  | 3.3. Volver a la pantalla de crear cita|