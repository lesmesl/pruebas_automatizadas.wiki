# EL CREADOR DE TAGS NO CUENTA LOS ESPACIOS EN LA DESCRIPCION

# COMPORTAMIENTO ESPERADO
El campo descripción debería contar los espacios como un caractér mas para validar los 500 caractéres máximo

# COMPORTAMIENTO ACTUAL
Se pueden agregar tantos espacios como se desee sin afectar el conteo de caracteres.

# PASOS PARA REPRODUCIR DEFECTO
- Crear un nuevo tag
- Agregar una descripción con muchos espacios entre las palabras.


# EVIDENCIAS
![incidencia-5](incidencia_5.png)

# CONTEXTO
Instalación Ghost Local

Sistema operativo Mac.

Versión de Ghost v5.69.1

Google Chrome: Version 117.0.5938.132 (Official Build) (arm64)

# INFORMACIÓN ADICIONAL
Texto agregado:
```shell
ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ                             ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ                            ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕb                                    ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ
```