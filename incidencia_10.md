# EL LABEL DE UN MIEMBRO PUEDE ROMPER LA VISUAL SI SE USA NOMBRES MUY LARGOS. 

# COMPORTAMIENTO ESPERADO
Se espera que la visual de un Label se adapte de manera horizontal a medida que se escribe sin afectar la visual de la pagina.

# COMPORTAMIENTO ACTUAL
La visual de la pagina se rompe y el formulario queda desorganizado.

# PASOS PARA REPRODUCIR DEFECTO
- Crear un miembro.
- Agregar un label.
- Escribir un label con más de 200 caracteres.


# EVIDENCIAS
![incidencia-10](incidencia_10.png)

# CONTEXTO
Instalación Ghost Local

Sistema operativo Mac.

Versión de Ghost v5.69.1

Google Chrome: Version 117.0.5938.132 (Official Build) (arm64)

# INFORMACIÓN ADICIONAL
Nuevo texto del label:
```shell
asdefasdfasdfasdfasdf asdfasdfa adsf asdfasdfasfasdf adfad asdf adfasdf asdf asdfasdf adf adfasdfas fasdfasdfasdfa adsf asdfasdfasfasdf adfad asdf adfasdf asdf asdfasdf adf adfasdfas fasdf
```