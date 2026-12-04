# Bitácora semana 02 sesión 03

## Identificación
- Código de estudiante: wfcapaza@gmail.com
- Entorno utilizado: Kali Linux
- Estado: ejecutado
- Ruta real de trabajo: /home/kali/ucps-s02

## Comandos y resultados

```text
Comando: cd ~
Salida:
[Sin salida de texto]

Comando: pwd
Salida:
/home/kali

Comando: mkdir ucps-s02
Salida:
[Sin salida de texto]

Comando: cd ucps-s02
Salida:
[Sin salida de texto]

Comando: mkdir docs archivo registros reportes
Salida:
[Sin salida de texto]

Comando: pwd
Salida:
/home/kali/ucps-s02

Comando: ls
Salida:
archivo  docs  registros  reportes

Comando: nano docs/inventario.txt
Salida:
[Sin salida de texto]

Comando: cat docs/inventario.txt
Salida:
servidor archivos e inventario
router comunicacion
cajas venta y consulta

Comando: nano registros/servicios.log
Salida:
[Sin salida de texto]

Comando: ls docs
Salida:
inventario.txt

Comando: ls registros
Salida:
servicios.log

Comando: cat docs/inventario.txt
Salida:
servidor archivos e inventario
router comunicacion
cajas venta y consulta

Comando: less registros/servicios.log
Salida:
[Sin salida registrada al regresar de less; la pantalla interactiva no figura en la evidencia.]

Comando: less registros/servicios.log
Salida:
[Sin salida registrada al regresar de less; la pantalla interactiva no figura en la evidencia.]

Comando: less registros/servicios.log
Salida:
[Sin salida registrada al regresar de less; la pantalla interactiva no figura en la evidencia.]

Comando: cd docs
Salida:
[Sin salida de texto]

Comando: pwd
Salida:
/home/kali/ucps-s02/docs

Comando: cd ..
Salida:
[Sin salida de texto]

Comando: pwd
Salida:
/home/kali/ucps-s02

Comando: cp -i docs/inventario.txt docs/revision.txt
Salida:
[Sin salida de texto]

Comando: ls docs
Salida:
inventario.txt  revision.txt

Comando: mv -i docs/revision.txt docs/informe.txt
Salida:
[Sin salida de texto]

Comando: ls docs
Salida:
informe.txt  inventario.txt

Comando: mv -i docs/informe.txt archivo/informe.txt
Salida:
[Sin salida de texto]

Comando: ls docs
Salida:
inventario.txt

Comando: ls archivo
Salida:
informe.txt

Comando: cp -i archivo/informe.txt docs/borrador.txt
Salida:
[Sin salida de texto]

Comando: ls docs
Salida:
borrador.txt  inventario.txt

Comando: pwd
Salida:
/home/kali/ucps-s02

Comando: ls docs
Salida:
borrador.txt  inventario.txt

Comando: rm -i docs/borrador.txt
Salida:
rm: remove regular file 'docs/borrador.txt'?

Comando: ls docs
Salida:
borrador.txt  inventario.txt

Comando: rm -i docs/borrador.txt
Salida:
rm: remove regular file 'docs/borrador.txt'? y

Comando: ls docs
Salida:
inventario.txt

Comando: ls archivo
Salida:
informe.txt

Comando: cp -i docs/inventario.txt docs/nota.txt
Salida:
[Sin salida de texto]

Comando: mv -i docs/nota.txt archivo/nota-revisada.txt
Salida:
[Sin salida de texto]

Comando: ls archivo
Salida:
informe.txt  nota-revisada.txt

Comando: mv -i docs/nota-revisada.txt archivo/nota-revisada.txt
Salida:
mv: cannot stat 'docs/nota-revisada.txt': No such file or directory

Comando: ls docs
Salida:
inventario.txt

Comando: ls archivo
Salida:
informe.txt  nota-revisada.txt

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
```

## Reto y explicación
- Mi propuesta antes de ejecutar: Copiar el inventario a `docs/nota.txt` y luego renombrar y mover la copia a `archivo/nota-revisada.txt`. Esta propuesta se reconstruye a partir de los comandos ejecutados; no se cuenta con un registro previo.

  ```bash
  cp -i docs/inventario.txt docs/nota.txt
  mv -i docs/nota.txt archivo/nota-revisada.txt
  ```
- Resultado observado: `ls docs` mostró `inventario.txt` y `ls archivo` mostró `informe.txt  nota-revisada.txt`.
- Explicación: Utilicé `mv` para cambiar el nombre y la ubicación en una sola operación. El inventario original permaneció en `docs`.

## Cierre
- Qué aprendí: Aprendí a crear directorios, leer archivos y copiar, renombrar, mover y eliminar archivos de forma controlada.
- Duda o error y cómo lo revisé: En el primer intento con `rm -i`, el borrador permaneció; repetí el comando y confirmé con `y`. También intenté mover `docs/nota-revisada.txt` cuando ya se encontraba en `archivo`, lo que produjo el error `No such file or directory`. Verifiqué ambas carpetas con `ls` y comprobé que el resultado era correcto.
- Qué quedó pendiente: Publicar esta bitácora y verificar el commit en GitHub.
- Enlace del archivo en GitHub: Pendiente de publicación.

## Preguntas de la sesión
- Diferencia entre copiar y mover: `cp` crea una copia y conserva el archivo de origen; `mv` cambia su nombre o ubicación sin mantenerlo en la ruta anterior.
- Cómo salir de less: Presionando `q`.
- Precaución que tomé con rm: Verifiqué mi ubicación con `pwd`, comprobé el nombre del borrador con `ls docs` y utilicé `rm -i` para confirmar únicamente la eliminación de `docs/borrador.txt`.
