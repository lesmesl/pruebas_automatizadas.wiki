# NO CARGA LOS ESTILOS DE BOOTSTRAP

# COMPORTAMIENTO ESPERADO
Deberían cargarse los estilos de bootstrap y el botón hola mundo debe 
presentarse de color azul con letras blancas.

# COMPORTAMIENTO ACTUAL
El botón se presenta de color marfil con letras negras

# PASOS PARA REPRODUCIR DEFECTO
- Selecciona la sección posts
- Presiona el botón NEW
- Se crea un Post con cuerpo HTML
- Se publica el Post.


# EVIDENCIAS
![estilos errados](incidencia_1.1.png)

# CONTEXTO
Instalación Ghost Local

Sistema operativo Mac.

Versión de Ghost v5.69.1

Google Chrome: Version 117.0.5938.132 (Official Build) (arm64)

# INFORMACIÓN ADICIONAL
Plantilla de prueba
```html
<!DOCTYPE html>
<html lang="es">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hola Mundo con Bootstrap</title>
    <!-- Agregar los enlaces a los archivos de Bootstrap CSS y JS -->
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css"
        integrity="sha384-ggOyR0iXCbMQv3Xipma34MD+dH/1fQ784/j6cY/iJTQUOhcWr7x9JvoRxT2MZw1T" crossorigin="anonymous">
</head>

<body>
    <div class="container mt-5">
        <h1>Hola Mundo con Bootstrap</h1>
        <!-- Botón con la clase "btn btn-primary" de Bootstrap -->
        <button id="btnHolaMundo" class="btn btn-primary">Hola Mundo</button>
    </div>

    <div class="container mt-3">
        <!-- Div para mostrar el mensaje -->
        <div id="mensaje"></div>
    </div>

    <!-- Agregar el archivo de Bootstrap JS al final del cuerpo del documento para mejorar el rendimiento -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"
        integrity="sha384-Bw4fy1r0bhu89cRdQjw7k4pBwsZaJwlvq6F/80/1Iuq6l2H6Pz1Un6o6w5oexj5" crossorigin="anonymous"></script>

    <!-- Script para manejar el clic del botón y mostrar el mensaje -->
    <script>
        // Obtener el botón por su id
        var btnHolaMundo = document.getElementById("btnHolaMundo");
        // Obtener el elemento del mensaje por su id
        var mensaje = document.getElementById("mensaje");

        // Agregar un evento clic al botón
        btnHolaMundo.addEventListener("click", function () {
            // Mostrar el mensaje cuando se hace clic en el botón
            mensaje.textContent = "¡Hola Mundo!";
        });
    </script>
</body>

</html>

```