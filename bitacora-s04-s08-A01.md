# Bitácora Semana 04 - Sesión 08

Código: wfcapaza@gmail.com
Entorno: Kali Linux
Estado: ejecutado
Caso simulado de Tiendas Mass, Perú.

Nota: Los comandos precedidos por $ se transcriben de la evidencia de la terminal. Cuando no hay texto entre comandos, no se registró salida visible. Las predicciones se expresan como resultados esperados, sin afirmar que se registraron previamente.

## Ejercicio 1: Comprobar nombres antes de crear

### Antes
Antes de crear las cuentas y el grupo, se esperaba que getent no devolviera coincidencias y que /srv/ucps-s04 no existiera.

### Comandos y salida real
```text
$ getent passwd ucps_caja_04
$ getent passwd ucps_audit_s04
$ getent group ucps_s04
$ ls -ld /srv/ucps-s04
ls: cannot access '/srv/ucps-s04': No such file or directory
```

### Después
Las tres consultas no mostraron texto y la carpeta no existía. Sin embargo, en la primera consulta escribí ucps_caja_04 en lugar de ucps_caja_s04. Por ello, esa salida no demuestra la ausencia previa del nombre exacto de la cuenta caja.

### Comprobación y recuperación
La ausencia del usuario audit, el grupo y la carpeta coincidió con lo esperado. La verificación previa del nombre exacto de caja fue incompleta; la cuenta correcta aparece posteriormente en id tras ejecutar adduser. No se eliminó ni restauró ninguna cuenta en este paso.

## Ejercicio 2: Crear usuarios y grupo; comprobar con id

### Antes
Se iba a preparar un grupo y dos cuentas de prueba sin acceso por contraseña ni privilegios sudo. Se esperaba que las dos cuentas todavía no pertenecieran al grupo ucps_s04.

### Comandos y salida real
```text
$ sudo groupadd ucps_s04
$ getent group ucps_s04
ucps_s04:x:1001:
$ sudo adduser --disabled-password --gecos "" ucps_caja_s04
$ sudo adduser --disabled-password --gecos "" ucps_audit_s04
$ id ucps_caja_s04
uid=1002(ucps_caja_s04) gid=1002(ucps_caja_s04) groups=1002(ucps_caja_s04),100(users)
$ id ucps_audit_s04
uid=1003(ucps_audit_s04) gid=1003(ucps_audit_s04) groups=1003(ucps_audit_s04),100(users)
```

### Después
El grupo ucps_s04 quedó con GID 1001. La cuenta caja tiene UID y GID 1002, y audit tiene UID y GID 1003. Las dos cuentas aparecen con su grupo principal y el grupo users, sin pertenecer aún a ucps_s04.

### Comprobación y recuperación
Las salidas de getent e id confirmaron la existencia de las cuentas y el grupo y que las cuentas no tenían todavía la membresía de laboratorio. No se observó un mensaje de error durante la creación. No fue necesario restaurar nada.

## Ejercicio 3: Agregar caja al grupo y comparar con audit

### Antes
Ninguna de las cuentas pertenecía a ucps_s04. Se esperaba agregar únicamente a caja, manteniendo sus demás grupos suplementarios.

### Comandos y salida real
```text
$ sudo usermod -aG ucps_s04 ucps_caja_s04
$ getent group ucps_s04
ucps_s04:x:1001:ucps_caja_s04
```

### Después
El comando usermod -aG agregó al usuario caja al grupo ucps_s04. La opción -a conserva sus grupos suplementarios y -G indica el grupo que se agrega. Audit no aparece como miembro del grupo.

### Comprobación y recuperación
getent confirmó la membresía de caja. La comparación de ambos usuarios mediante id se realizó al final de la práctica y quedó registrada en el ejercicio 6: caja pertenece a ucps_s04 y audit no. Se conservó esa configuración.

## Ejercicio 4: Preparar carpeta 770 y reporte 660

### Antes
El directorio /srv/ucps-s04 aún no existía. Se esperaba crear una carpeta con propietario root, grupo ucps_s04 y modo 770, y una copia del reporte con modo 660.

### Comandos y salida real
```text
$ sudo mkdir /srv/ucps-s04
$ sudo chown root:ucps_s04 /srv/ucps-s04
$ sudo chmod 770 /srv/ucps-s04
$ ls -ld /srv/ucps-s04
drwxrwx--- 2 root ucps_s04 4096 Dec 22 21:02 /srv/ucps-s04
$ sudo cp ~/ucps-s04/reporte.txt /srv/ucps-s04/reporte.txt
$ sudo chown root:ucps_s04 /srv/ucps-s04/reporte.txt
$ sudo chmod 660 /srv/ucps-s04/reporte.txt
$ sudo ls -l /srv/ucps-s04/
total 4
-rw-rw---- 1 root ucps_s04 34 Dec 22 21:05 reporte.txt
```

### Después
La carpeta quedó en 770 (rwxrwx---) y el archivo en 660 (rw-rw----), ambos con propietario root y grupo ucps_s04. El propietario y el grupo tienen acceso a la carpeta, y pueden leer y escribir el archivo. Los demás usuarios no tienen permisos ordinarios. El permiso x del directorio permite atravesarlo y acceder a sus elementos.

### Comprobación y recuperación
Los modos y propietarios coincidieron con lo esperado mediante ls -ld y ls -l. El reporte original de la sesión 07 se conservó al copiarlo con cp. No fue necesario restaurar nada.

## Ejercicio 5: Contrastar lectura y escritura con ambas cuentas

### Antes
Caja pertenecía a ucps_s04 y audit estaba fuera del grupo. Se esperaba que caja pudiera leer y escribir el reporte y que audit no pudiera realizar ninguna de esas operaciones.

### Comandos y salida real
```text
$ sudo -u ucps_caja_s04 cat /srv/ucps-s04/reporte.txt
Reporte simulado de Tiendas Masss
$ sudo -u ucps_audit_s04 cat /srv/ucps-s04/reporte.txt
cat: /srv/ucps-s04/reporte.txt: Permission denied
$ sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
$ echo $?
0
$ sudo -u ucps_audit_s04 test -w /srv/ucps-s04/reporte.txt
$ echo $?
1
```

### Después
Caja pudo leer el contenido y test -w devolvió 0, indicando que puede escribir. Audit recibió Permission denied al leer, y su comprobación de escritura retornó 1. La opción sudo -u permitió ejecutar las pruebas con la identidad de cada cuenta, sin realizar las lecturas como root.

### Comprobación y recuperación
Los resultados coincidieron con la predicción. El comando echo $? se ejecutó inmediatamente después de cada test. Se comprobó escritura sin alterar el reporte; no fue necesario restaurar nada.

## Ejercicio 6: Cambiar a 640, comprobar y restaurar 660

### Antes
El archivo tenía modo 660 y caja podía leer y escribir. Se esperaba que 640 retirara la escritura al grupo manteniendo su lectura, y que la restauración a 660 devolviera la escritura.

### Comandos y salida real
```text
$ sudo chmod 640 /srv/ucps-s04/reporte.txt
$ sudo ls -l /srv/ucps-s04/reporte.txt
-rw-r----- 1 root ucps_s04 34 Dec 22 21:05 /srv/ucps-s04/reporte.txt
$ sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
$ echo $?
1
$ sudo -u ucps_caja_s04 cat /srv/ucps-s04/reporte.txt
Reporte simulado de Tiendas Masss
$ sudo chmod 660 /srv/ucps-s04/reporte.txt
$ sudo -u ucps_caja_s04 test -w /srv/ucps-s04/reporte.txt
$ echo $?
0
$ id ucps_caja_s04
uid=1002(ucps_caja_s04) gid=1002(ucps_caja_s04) groups=1002(ucps_caja_s04),100(users),1001(ucps_s04)
$ id ucps_audit_s04
uid=1003(ucps_audit_s04) gid=1003(ucps_audit_s04) groups=1003(ucps_audit_s04),100(users)
$ getent group ucps_s04
ucps_s04:x:1001:ucps_caja_s04
$ ls -ld /srv/ucps-s04
drwxrwx--- 2 root ucps_s04 4096 Dec 22 21:05 /srv/ucps-s04
$ sudo ls -l /srv/ucps-s04
total 4
-rw-rw---- 1 root ucps_s04 34 Dec 22 21:05 reporte.txt
```

### Después
Con 640, caja perdió la escritura directa al archivo (test -w devolvió 1), pero mantuvo la lectura. Luego de restaurar 660, test -w devolvió 0. Audit continúa fuera de ucps_s04 y no tiene acceso por la categoría otros, que permanece en 0, ni permiso de paso por el directorio 770. Esta última conclusión se basa en la configuración observada; no repetí la prueba con audit durante el cambio a 640.

### Comprobación y recuperación
Se obtuvo la secuencia esperada: escritura permitida (0), denegada (1) y recuperada (0). El listado final confirma el archivo 660 y el directorio 770. Las cuentas se mantuvieron para la revisión del laboratorio. El permiso de escritura del directorio puede permitir al grupo eliminar o reemplazar entradas, aunque el archivo temporalmente esté en 640.

## Cierre

Qué aprendí: Aprendí a crear usuarios y grupos de prueba, asignar grupos suplementarios, proteger archivos y directorios y comprobar permisos reales con sudo -u y test -w. Comprendí cómo retirar y recuperar el acceso de escritura sin modificar el contenido del reporte.

Qué quedó pendiente y por qué: Los ejercicios prácticos y sus comprobaciones finales están realizados. La consulta inicial del nombre exacto de caja no quedó registrada; documenté esa diferencia sin inventar resultados. Falta completar el código de estudiante, publicar la bitácora y comprobar el commit en GitHub.

Enlace al commit en GitHub: Pendiente de publicación.

Hash del commit: Pendiente de publicación.

No registrar contraseñas, tokens ni datos personales de otros usuarios.
