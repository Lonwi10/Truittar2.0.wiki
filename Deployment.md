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