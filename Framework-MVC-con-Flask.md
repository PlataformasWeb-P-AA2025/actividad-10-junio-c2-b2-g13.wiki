# Cambio de CGI a MVC

## Paso a paso de la ejecución

Paso 1. Instalar las dependencias necesarias: pip install flask y pip install flask_sqlalchemy  
Paso 2. Borrar el archivo instance/usuarios.db  
Paso 3. Ejecutar este comando python db.py para crear la base de datos y luego python run.py para levantar el proyecto en flask.

## Archivos creados

![WhatsApp Image 2025-06-10 at 11 05 22 AM(2)](https://github.com/user-attachments/assets/347f70dd-79c5-4506-804b-3a182a3703a8)

* run.py: Inicia la aplicación Flask y la ejecuta en modo de desarrollo.

* app/_init_.py: Configura Flask y la base de datos usando SQLAlchemy.

* app/models.py: Define el modelo Usuario, que representa los nombres almacenados en la base de datos.

* app/views.py: Contiene la lógica para procesar los datos, obtener el nombre ingresado y almacenarlo en la base de datos.

* app/routes.py: Define las rutas de la aplicación, conectando URLs con funciones que renderizan páginas HTML.

* templates/index.html: Página principal, con un enlace para acceder a la funcionalidad de ingreso de nombres.

* templates/saludo.html: Plantilla que muestra el nombre ingresado y un formulario para introducir nuevos nombres.

* instance/usuarios.db: Archivo de base de datos SQLite donde se almacenan los nombres.

* db.py: Archivo que al ejecutarlo genera la base de datos en sqllie.

## Evidencias

### Evidencia 1
![WhatsApp Image 2025-06-10 at 11 05 22 AM(1)](https://github.com/user-attachments/assets/bfdfc644-fc34-4df3-87d8-1fe46d613ab8)

### Evidencia 2
![WhatsApp Image 2025-06-10 at 11 05 22 AM](https://github.com/user-attachments/assets/3e858b86-545e-4f9f-955f-172398df77ed)
