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
| Mockup| ![Presentación1](https://user-images.githubusercontent.com/69486071/192387570-68972c07-ed03-4336-b1e8-6f662a70ce2e.png)



## Flujo

| Actor | Sistema|
| -----| ---- |
| 1. El sistema valida que los campos que no estén vacío y verificar que el usuario se encuentre en el sistema ,la contraseña solo se aceptan numeros ,nada de caracteres y caracteres especiales |  |
| 2. Hacer click sobre botón "Guardar"| 3. Validar que los datos no estén vacíos  |

## Excepciones

| Paso | Solución|
| -----| ---- |
| 1. El sistema señala el campo de texto que se encontrara vacío | 
| 3. Los datos no son vacíos | 3.1. No almaceno  |
|  | 3.2. Mensaje en pantalla "Datos vacíos"|
