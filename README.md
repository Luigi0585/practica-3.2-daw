# practica-3.2-daw
## Lo que incluye la configuración de compose.yaml: 

image: mysql:8.4 --> Descarga y usa la versión 8.4 de MySQL.

environmet --> Crea la base de datos inicial y sus usuarios usando contraseñas guardadas en el archivo .env.

volumes: - db_data:/var/lib/mysql --> Guarda los datos de MySQL en db_data (almacenamiento persistente de Docker; al borrar o reiniciar el contenedor los datos NO van a borrarse).

networks: -backend --> Conecta la base de datos a una red interna privada.

healthcheck --> Comprueba cada 10 segundos si MySQL ya arrancó y responde (mysqladmin ping). Avisa a Wordpress cuando puede conectarse.

image: wordpress:6 --> Descarga la versión 6 de Wordpress.

depends_on:  db:  condition: service_healthy  --> Obliga a Wordpress a esperar hasta que el healthchech de db confirme que MySQL está completamente listo, evitando errores de conexión al arrancar.

ports: - "8080:80" --> Abre el puerto 8080 de la instancia y redirige todo el tráfico al puerto 80 interno de Wordpress.

environment --> Indica a Wordpress cómo conectarse a la base de datos.

WORDPRESS_DB_HOST --> Es literalmente db.

volumes: - wp_data:/var/www/html --> Guarda los archivos de Wordpress (temas, plugins, e imágenes subidas) de forma permanente en el volumen wp_data.

volumes:  db_data:  wp_data: --> Inidican a Docker que cree y gestione esos espacios de alamcenamiento persistente (db_data y wp_data) en el disco de la instancia.

networks:  backend: --> Crea la red virtual aislada para que wordpress y db hablen entre sí de forma segura.




Tras haber creado el repositorio desde GitHub, se hace el primer commit, incluyendo a los archivos .env y compose.yaml (esto es por crear estos archivos antes del primer commit, lo cuál es fallo mío).
![repo](practica-3.2-daw/images/repo.png)

Se inicia la aplicación y se comprueba el estado de los servicios.
![docker](practica-3.2-daw/images/docker.png)

Se entra a Wordpress.
![wordpress](practica-3.2-daw/images/wordpress.png)

Probamos a crear un nuevo sitio.
![nuevoSitio](practica-3.2-daw/images/nuevoSitio.png)

El sitio se ha creado con éxito.
![sitioCreado](practica-3.2-daw/images/sitioCreado.png)

Enlace del repositorio de esta práctica: https://github.com/Luigi0585/practica-3.2-daw.git