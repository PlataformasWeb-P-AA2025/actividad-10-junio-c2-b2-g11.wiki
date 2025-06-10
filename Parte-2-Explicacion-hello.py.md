### ¿Qué hace `hello.py`?

hello.py es un saludo escrito en Python que se ejecuta mediante CGI.  
Su lógica se puede resumir en tres partes:

1. **Confirmar la ejecución de Python a través de CGI**  
   Al cargar la URL correspondiente y recibir la página generada por este archivo, se verifica que Apache tiene habilitado `mod_cgi` y que puede lanzar scripts Python sin errores.

2. **Obtener un nombre del usuario y crear HTML dinámico**  
   - El script lee el parámetro name desde la cadena de consulta o desde el formulario (`?name=Ana`).  
   - Si el parámetro no existe, utiliza el valor predeterminado “Invitado”.  
   - Ese valor se inserta en un encabezado `<h1>` para mostrar un saludo personalizado.

3. **Permitir al visitante probar diferentes nombres al instante**  
   - Incluye un formulario de método GET con `action="hello.py"`.  
   - El usuario escribe un nuevo nombre, hace clic en Enviar y recibe la versión actualizada de la página en la misma ruta, sin redirecciones adicionales.

---
¿Funcionamiento del Codigo?
![imagen](https://github.com/user-attachments/assets/264c065e-319f-498f-aea3-c4b5f22155bf)
