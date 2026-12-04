# Bitácora semana 02 sesión 04

## Identificación
- Código de estudiante: wfcapaza@gmail.com
- Entorno utilizado: Kali Linux
- Estado: ejecutado
- Ruta real de trabajo: /home/kali/ucps-s02

## Comandos y resultados

```text
Comando: grep "ERROR" registros/servicios.log
Salida:
08:05 ERROR caja01 sin_conexion
08:12 ERROR caja02 inventario_no_disponible

Comando: grep -n "ERROR" registros/servicios.log
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible

Comando: grep -ni "ERROR" registros/servicios.log
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido

Comando: find registros -type f -name "*.log"
Salida:
registros/servicios.log

Comando: ls reportes
Salida:
[Sin salida de texto]

Comando: grep -ni "ERROR" registros/servicios.log > reportes/errores.txt
Salida:
[Sin salida de texto]

Comando: cat reportes/errores.txt
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido

Comando: printf "Revision de practica completada|
Salida:
dquote>

Comando: cat reportes/errores.txt
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido

Comando: printf "Revision de practica completada\n" >> reportes/errores.txt
Salida:
[Sin salida de texto]

Comando: cat reportes/errores.txt
Salida:
2:08:05 ERROR caja01 sin_conexion
5:08:12 ERROR caja02 inventario_no_disponible
7:08:18 error caja01 reintento_fallido
Revision de practica completada

Comando: grep -i "ERROR" registros/servicios.log | grep "caja01"
Salida:
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido

Comando: ls reportes
Salida:
errores.txt

Comando: grep -i "ERROR" registros/servicios.log | grep "caja01" > reportes/caja01.txt
Salida:
[Sin salida de texto]

Comando: cat reportes/caja01.txt
Salida:
08:05 ERROR caja01 sin_conexion
08:18 error caja01 reintento_fallido

Comando: ls -R ~/ucps-s02
Salida:
/home/kali/ucps-s02:
archivo  docs  registros  reportes

/home/kali/ucps-s02/archivo:
informe.txt  nota-revisada.txt

/home/kali/ucps-s02/docs:
inventario.txt

/home/kali/ucps-s02/registros:
servicios.log

/home/kali/ucps-s02/reportes:
caja01.txt  errores.txt
```

## Reto y explicación
- Mi propuesta antes de ejecutar: Filtrar los errores sin distinguir mayúsculas y minúsculas, seleccionar los registros de caja01 y guardar el resultado. La propuesta se reconstruye a partir de los comandos ejecutados; no se cuenta con un registro previo.

  ```bash
  grep -i "ERROR" registros/servicios.log | grep "caja01" > reportes/caja01.txt
  ```
- Resultado observado:

  ```text
  08:05 ERROR caja01 sin_conexion
  08:18 error caja01 reintento_fallido
  ```
- Explicación: El primer `grep` seleccionó los errores, el segundo conservó las líneas de caja01 y la redirección guardó el resultado en `reportes/caja01.txt`.

## Cierre
- Qué aprendí: Aprendí a buscar contenido y archivos, combinar filtros mediante tuberías y guardar o agregar resultados a un reporte.
- Duda o error y cómo lo revisé: Al escribir `printf` dejé una comilla doble sin cerrar y apareció `dquote>`. Comprobé con `cat` que el reporte aún tenía las tres coincidencias originales. Luego ejecuté correctamente `printf "Revision de practica completada\n" >> reportes/errores.txt` y verifiqué que se agregó la nota.
- Qué quedó pendiente: Publicar la bitácora y `caja01.txt`, y verificar el commit en GitHub.
- Enlace del archivo en GitHub: Pendiente de publicación.

## Preguntas de la sesión
- Diferencia entre grep y find: `grep` busca líneas que coinciden con un patrón dentro del contenido; `find` permite localizar archivos o directorios según criterios como el nombre.
- Qué hacen `>`, `>>` y la tubería `|`: `>` crea un archivo o reemplaza su contenido con la salida del comando; `>>` agrega la salida al final sin eliminar lo anterior; `|` conecta la salida de un comando con la entrada del siguiente.
- Qué evidencia muestra el caso caja01 y qué no permite concluir: El registro muestra un error de conexión a las 08:05 y un reintento fallido a las 08:18. Estos eventos no permiten determinar la causa raíz del problema sin información adicional.
