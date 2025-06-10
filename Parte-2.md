# hello.py
# ¿Qué está haciendo **hello.py**?

Imaginé un “hola-mundo” web para comprobar que mi servidor realmente corre scripts Python con CGI.  
Este archivo se encarga de:

---

## 1. Preparar la respuesta

| Línea | ¿Por qué existe? |
|-------|------------------|
| `#!/usr/bin/env python3` | Le dice a Linux que ejecute el archivo con Python 3. |
| Cabecera `Content-Type`  | El navegador necesita saber que la respuesta será **HTML en UTF-8**. |

---

## 2. Leer el nombre del visitante

```python
form = cgi.FieldStorage()
name = form.getvalue('name', 'Invitado')
