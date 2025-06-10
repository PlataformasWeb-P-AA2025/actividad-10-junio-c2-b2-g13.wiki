## Parte 1. Importación del módulo cgi  

`import cgi`

Permite manejar datos enviados mediante formularios web.

## Parte 2. Encabezado HTTP  
`print("Content-Type: text/html; charset=UTF-8")`  
`print()`

Informa al navegador que el contenido devuelto es HTML. La línea vacía (print()) es obligatoria para que el servidor interprete correctamente la respuesta.
## Parte 3. Forms
`form = cgi.FieldStorage())`   
Recoge los datos enviados por el usuario.  
Si el usuario ha introducido su nombre en el formulario, se captura con `form.getvalue('name', 'Invitado')`. Si no se proporciona el parámetro name, se usa "Invitado" como valor predeterminado.  
## Parte 4.Html  

`print(f"""`  
`<html>`  
`<head><title>Ejemplo CGI</title></head>`  
`<body>`  
    `<h1>¡Hola, {name}!</h1>`  
    `<p>Este es un ejemplo básico de un script CGI en Python.</p>`  
    `<form method="GET" action="hello.py">`  
        `<label for="name">Escribe tu nombre: </label>`  
        `<input type="text" id="name" name="name">`  
        `<input type="submit" value="Enviar">`  
   `</form>`  
`</body>`  
`</html>`  
`""")`  

Por ultimo se imprime un bloque HTML con un encabezado h1, un mensaje de bienvenida y un formulario. El formulario permite al usuario introducir su nombre y enviarlo a hello.py mediante el método GET.

# Evidencia 1.
![WhatsApp Image 2025-06-10 at 9 24 49 AM](https://github.com/user-attachments/assets/17bd1953-5351-42da-84f7-4da4bfcb9d47)


# Evidencia 2.  
![WhatsApp Image 2025-06-10 at 9 38 50 AM](https://github.com/user-attachments/assets/39ae3fa3-d269-4e5e-ba09-83c3e9774001)

