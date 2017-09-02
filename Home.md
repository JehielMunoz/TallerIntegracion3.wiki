* Welcome to the TallerIntegracion3 wiki!


Pueden revisar si tienen la ultima versión de php:
>php -v

si no la tuviesen actualicen su XAMPP o busquen una forma de actualizarlo.

Para que la conexión a la base funcione deben des-comentar lo siguiente en su archivo c:/xampp/php/php.ini o donde se encuentre la instalación de su php:

![Necesitan ese .dll](http://pillan.inf.uct.cl/~mmunoz/Screenshot_346.png)

Deben bajar composer desde getcomposer.org versión windows  luego activan cuando instalen activen modo desarrollador. siguiente, siguiente, siguiente. Luego dentro de la carpeta principal del proyecto:

>composer update 

Para corre laravel deben tener php >= 7.0.0 y ejecutar este comando en el directorio del proyecto y su postgres corriendo con la configuración del archivo .env en el directorio del proyecto:
>php artisan serve


Luego en otra consola y en el directorio prueben si funciono correctamente con:
>php artisan migrate

debería salir algo así:
![Todo funcionando](http://pillan.inf.uct.cl/~mmunoz/Screenshot_347.png)
Pueden además ejecutarlo con XAMPP o WAMPP con su servidor de apache dedicado si desean.

La documentación está en inglés pero está buenisima, les dejo el link.
[https://laravel.com/docs/5.5](https://laravel.com/docs/5.5)

Las versiones que trabajaremos para que tengan en su PC serán:

* Php     >= 7.0.0
* Laravel    5.0.* LTS
* Postgres   9.5 con Pgadmin 3
* jQuery     ...
* Bootstrap  ...
* ...


