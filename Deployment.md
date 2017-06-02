<h2> Como poner Truittar a funcionar </h2>
<h5>Instalariamos lo que viene siendo todo lo necesario para que funcione</h5>
<p>sudo apt-get install composer git php7.0 php7.0-mbstring</p>
<h5> Hacemos un gitclone del proyecto de Truittar </h5>
<p>git clone https://github.com/Lonwi10/Truittar2.0</p>
<img src="https://fotos.subefotos.com/0b5e00e6ff4accb122a8477d3209e109o.png">
<h5> Empezariamos a hacer las modificaciones necesarias en el proyecto para empezar a ponerlo en marcha localmente </h5>
<p>composer install</p>
<img src="https://fotos.subefotos.com/5349ec8263e8822196a76eb0251a5dc7o.png">
<p>cp .env.example .env</p>
<p>php artisan key:generate</p> 
<img src="https://fotos.subefotos.com/6dee9b5f31517789369b00d42fe6e923o.png">
<p>Modificar .env:</p>
<img src="https://fotos.subefotos.com/8913d204e14fee28893022f5e7be14cdo.png">
<img src="https://fotos.subefotos.com/1f14cab015d93ab4ed8b334461144b49o.png">
<p>Migrar la base de datos y poner en marcha:</p>
<p>php artisan migrate </p>
<img src="https://fotos.subefotos.com/d8ee7537bc1c9435e95e2731288a7301o.png">
<p>y asi tendriamos el truittar en funcionamiento local</p>
<h3> Poner en produccion nuestro servidor </h3>
<p>Primero iriamos a la carpeta de sites-available situado en apache2 y copiariamos el archivo por defecto a otro por ejemplo que se llame com.conf </p>
<img src="https://fotos.subefotos.com/745ca5d97894608dc697186714850b74o.png">
<p> Despues entrariamos en el archivo com.conf y escribiriamos lo siguiente </p>
<img src="https://fotos.subefotos.com/47ca3ee4df5cc559ba357149144e0b94o.png">
<p> Al acabar de modificar el archivo escribiriamos en la consola "sudo a2ensite com" para aplicar los cambios </p> 
<p> Seguidamente creariamos un directorio en www que se llame com y moveriamos el proyecto alli </p>
<img src="https://fotos.subefotos.com/67c1dfac93d86e93852015eb52134373o.png">
<p> Y finalmente lo unico que tendriamos que hacer ya, es cambiar los permisos como en la siguiente imagen </p>
<img src="https://fotos.subefotos.com/1cae1deb9f96a62ca96a3e2cb93008c6o.png">
<p> Reiniciarmos el apache (sudo service apache2 restart) y ya tendriamos el proyecto en produccion </p>

