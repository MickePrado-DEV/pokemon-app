Proyecto Pokémon Nest.js (Docker)
Este proyecto utiliza Docker Compose para levantar una aplicación Nest.js de Pokémon (creada por Klerith), junto con una base de datos MongoDB y una interfaz gráfica de usuario (Mongo Express) para administrar la base de datos.
Servicios Incluidos
poke-app: La aplicación principal de Nest.js.
db: La base de datos MongoDB (versión 6.0).
mongo-express: Una interfaz de usuario web para administrar la base de datos.
Prerrequisitos
Docker
Docker Compose
Configuración
Antes de iniciar los servicios, es necesario configurar las variables de entorno. Crea un archivo llamado .env en la misma carpeta que el archivo docker-compose.yml y añade el siguiente contenido:
# .env

# Nombre para la base de datos y el contenedor de MongoDB
# Este nombre se usará como hostname para la conexión
MONGO_DB_NAME=pokemon-db

# Credenciales de administrador para MongoDB
MONGO_USERNAME=admin
MONGO_PASSWORD=tu_contraseña_segura_aqui


Importante: Asegúrate de cambiar tu_contraseña_segura_aqui por una contraseña fuerte y secreta.
Cómo Ejecutar
Asegúrate de tener el archivo .env creado y configurado.
Abre una terminal en el directorio del proyecto.
Ejecuta el siguiente comando para construir e iniciar los contenedores en segundo plano (-d):
docker-compose up -d


Acceder a los Servicios
Una vez que los contenedores estén en funcionamiento, podrás acceder a los servicios desde tu navegador:
Aplicación Pokémon Nest.js:
URL: http://localhost:3000
Mongo Express (Administración de DB):
URL: http://localhost:8080
Usuario: admin (el MONGO_USERNAME de tu .env)
Contraseña: La MONGO_PASSWORD de tu .env
Detener los Servicios
Para detener y eliminar los contenedores, redes y volúmenes creados, ejecuta:
docker-compose down


Si deseas detener los servicios pero conservar el volumen de datos (para no perder la información de la base de datos), puedes usar:
docker-compose stop


Persistencia de Datos
Los datos de la base de datos MongoDB se almacenan en un volumen de Docker llamado poke-vol. Este volumen no se elimina al ejecutar docker-compose down (a menos que añadas la opción -v). Esto asegura que tus datos persistan aunque detengas y vuelvas a iniciar los contenedores.
