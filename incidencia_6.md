# EL VISUALIZADOR DE TAGS FALLA SI SE USA UNA SOLA PALABRA DE MAS DE 100 CARACTERES

# COMPORTAMIENTO ESPERADO
Se espera que la palabra se visualice de forma horizontal

# COMPORTAMIENTO ACTUAL
El nombre del tag se visualiza de forma vertical.

# PASOS PARA REPRODUCIR DEFECTO
- Crear un nuevo tag
- Agregarle un nombre de una sola palabra.


# EVIDENCIAS
![incidencia-6](incidencia_6.png)

# CONTEXTO
Instalación Ghost Local

Sistema operativo Mac.

Versión de Ghost v5.69.1

Google Chrome: Version 117.0.5938.132 (Official Build) (arm64)

# INFORMACIÓN ADICIONAL
Texto del nombre:
```shell
ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ                     ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ ɕ
```