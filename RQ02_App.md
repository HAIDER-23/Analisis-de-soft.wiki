### Autenticar usuario 
## Identificación
| Campo| Información|
| -----| ---- |
| Autor | Haider Carrascal - 26/09/2022 |
| Nombre | Autenticar usuario |
| Descripción | El sistema permite al administrador crear productos en la base de datos del sistema |
| Datos entrada| Nombre del producto, Código del producto, Precio del producto y cantidad del producto  |
| Datos salida| N/A |
| Actor | administrador |
| Requerimiento  base  |
| Precondiciones  | El administrador Ingreso al sistema|
| Postcondiciones | N/A |
| Mockup|



## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. El administrador inicia creación de un  nuevo producto | | 
| |2. El sistema permite que ingrese datos.|
|3.El administrador ingresa los datos del producto (Nombre del producto, Código del producto, Precio del producto y cantidad del producto).|4. El sistema valida que los campos no estén vacíos y que el código del producto esté disponible y los almacena.|
||5. El sistema presenta un aviso de operación exitosa, él producto quedo registrado|
## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. El sistema señala el campo de texto que se encontrara vacío. |No almaceno los datos |
| 2. El sistema genera un mensaje de advertencia donde mostrara la repetición del producto. |   |
| 3. El Nombre contiene caracteres especiales o el precio no es un numero positivo ,las cantidades no es un numero positivo|3.1No almaceno los datos |
||3.2Mostrar mensaje en pantalla "Información no valida estas utilizando (caracteres especiales) o el numero no es un entero positivo"|
||3.3 Mostrar mensaje en pantalla "Error, Ingrese nuevamente los datos"|
