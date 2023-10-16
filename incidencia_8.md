# EDITAR EL SLUG DE UN TAG NO REFRESCA LA PAGINA Y ROMPE EL REDIRECCIONAMIENTO.

# COMPORTAMIENTO ESPERADO
Se espera que después editar el slug de un tag y guardarlo, la página se refresque para no romper el redireccionamiento.

# COMPORTAMIENTO ACTUAL
Si edito el slug de un tag y avanzo y retrocedo página, obtengo un código de error 404 por que no encuentra el tag.

# PASOS PARA REPRODUCIR DEFECTO
- Crear un tag.
- Editar el slug del tag.
- Presionar Save.
- Presionar el botón retroceder del navegador.
- Presionar el botón avanzar del navegador.


# EVIDENCIAS
![incidencia-8](incidencia_8.png)
![incidencia-8-1](incidencia_8_1.png)

# CONTEXTO
Instalación Ghost Local

Sistema operativo Mac.

Versión de Ghost v5.69.1

Google Chrome: Version 117.0.5938.132 (Official Build) (arm64)

# INFORMACIÓN ADICIONAL
Nuevo texto del slug:
```shell
nuevo-link
```