# Explicación del Código CGI en Python

## 1. Importación del módulo `cgi`
Permite manejar datos enviados mediante formularios web.

## 2. Encabezado HTTP
```python
print("Content-Type: text/html; charset=UTF-8")
print()  # Línea vacía obligatoria


Lo que hace el codigo es lo siguiente:
Importación del módulo cgi: Que permite manejar datos enviados mediante formularios web.
print("Content-Type: text/html; charset=UTF-8"): Informa al navegador que el contenido devuelto es HTML. La línea vacía (print()) es obligatoria para que el servidor interprete correctamente la respuesta.
form = cgi.FieldStorage()): Recoge los datos enviados por el usuario. Si el usuario ha introducido su nombre en el formulario, se captura con form.getvalue('name', 'Invitado'). Si no se proporciona el parámetro name, se usa "Invitado" como valor predeterminado.
Por ultimo se imprime un bloque HTML con un encabezado (<h1>), un mensaje de bienvenida y un formulario. El formulario permite al usuario introducir su nombre y enviarlo a hello.py mediante el método GET.
