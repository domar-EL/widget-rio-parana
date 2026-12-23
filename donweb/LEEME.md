# Santa Fe durante el día, desde un hosting de Donweb

Reemplaza a `mac/`, en un hosting compartido de Donweb (panel Ferozo), que está en Argentina y sí
llega a Prefectura. `prefectura.php` corre a los :25 y :55 (5 minutos antes que el Action) como tarea programada, baja la tabla de
alturas (todos los puertos) y la publica en https://santafe.com.ar/widget-rios/prefectura.json. El
Action la lee de ahí en cada corrida y la guarda en `fuentes/prefectura.json`. Con eso, el widget de Santa Fe y las tablas del Paraná y del Uruguay
muestran el último registro del día y no solo la lectura de las 0:00.

No usa ningún token ni clave. No hay SSH: todo se instala desde el panel.

## Dónde está instalado

Cuenta de hosting "Santa Fe" (la de santafe.com.ar). En el servidor, carpeta
`/home/USUARIO/storagedir/widget-rios/`, que no se sirve por la web:

- `prefectura.php`: este script.
- `prefectura.log`: lo escribe el script cuando publica un dato o cuando algo falla.

El archivo publicado queda en `/home/USUARIO/public_html/widget-rios/prefectura.json`.

## Instalar en otra cuenta

1. En el panel de hosting, **Mi Sitio Web → Administrador de archivos**: crear la carpeta
   `widget-rios` dentro de `storagedir` y subir `prefectura.php`.
2. **Herramientas → Tareas programadas → Crear nuevo**: minutos `25,55`, el resto `*` y, como comando,
   `php /home/USUARIO/storagedir/widget-rios/prefectura.php`.

Límites del panel que cuestan tiempo si no se conocen:

- PHP solo puede leer `storagedir`, `public_html`, `tmp` y `tmpsite` (`open_basedir`). Un script en
  cualquier otra carpeta no corre y no deja ningún error: la tarea parece no hacer nada.
- El comando tiene que empezar con `php`, `curl`, `wget` o la ruta de un PHP de `/opt`; no acepta
  `;`, `|`, `(`, `)`, `\`, ni `php -d`. La salida se descarta, por eso el script escribe su registro.
- La frecuencia mínima es cada 5 minutos.

## Revisar

Abrir `prefectura.log` desde el Administrador de archivos. Cada dato nuevo deja una línea
`publicado: N puertos; Santa Fe […]`; si el dato no cambió, la corrida no escribe nada. Los errores (Prefectura no responde,
no se puede escribir el archivo) también quedan ahí.

## Desinstalar

Borrar la tarea programada y las carpetas `storagedir/widget-rios` y `public_html/widget-rios`.
