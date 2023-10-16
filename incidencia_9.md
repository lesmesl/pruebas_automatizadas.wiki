# EL SIMBOLO + EN EL CAMPO SLUG DE UN TAG ES REMPLAZADO POR EL SIMBOLO - EN VEZ DE REMPLAZARLO POR EL CODIGO %20

# COMPORTAMIENTO ESPERADO
Se espera que al editar el slug de un tag agregando el simbolo + este sea remplazado por el código %20 que es el caractér de escape para el simbolo + en una url

# COMPORTAMIENTO ACTUAL
El slug se guarda remplazando el simbolo + por el simbolo -

# PASOS PARA REPRODUCIR DEFECTO
- Crear un tag.
- Editar el slug del tag.
- Agregar el simbolo +
- Presionar el botón save.


# EVIDENCIAS
![incidencia_9](incidencia_9.png)
![incidencia_9_1](incidencia_9_1.png)

# CONTEXTO
Instalación Ghost Local

Sistema operativo Mac.

Versión de Ghost v5.69.1

Google Chrome: Version 117.0.5938.132 (Official Build) (arm64)

# INFORMACIÓN ADICIONAL
Nuevo texto del slug:
```shell
test+2
```