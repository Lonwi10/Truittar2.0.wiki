<h2> Como poner Truittar a funcionar </h2>
<p>Instalariamos lo que viene siendo todo lo necesario para que funcione</p>
<p>sudo apt-get install composer git php7.0 php7.0-mbstring</p>
<p>git clone https://github.com/Lonwi10/Truittar2.0</p>
<p>cd Truittar2.0</p>
<p>composer install</p>
<p>cp .env.example .env</p>
<p>php artisan key:generate</p> 
<p>Modificar .env:</p>
<p>DB_CONNECTION=mysql DB_DATABASE=truittar DB_USERNAME=root DB_PASSWORD=tucontraseña</p>
<p>Bajamos hasta abajo que salga la parte de mailtrap y colocaremos lo siguiente: MAIL_DRIVER=smtp MAIL_HOST=smtp.mailtrap.io MAIL_PORT=2525 MAIL_USERNAME=5ad7a8c82b426f MAIL_PASSWORD=949dc29923caa6</p>
<p>Migrar la base de datos y poner en marcha:</p>
<p>php artisan migrate </p>
<p>php artisan serve</p>
<p>y asi tendriamos el truittar en funcionamiento local o en una red</p>