mkdir [carpeta_raiz_dspace]
cd [carpeta_raiz_dspace]
mkdir [DSpace]
cd [DSpace]
1026  git clone https://github.com/DSpace/DSpace.git .
cd ..
1054  git clone https://github.com/DSpace/dspace-angular.git
cd [DSpace]
1028  docker compose -f docker-compose.yml -f docker-compose-cli.yml pull
1029  docker compose -f docker-compose.yml -f docker-compose-cli.yml build
1030  docker compose -f docker-compose.yml -f docker-compose-cli.yml up -d
1031  docker network ls
cd ..
cd dspace-angular
cd docker
1082  COMPOSE_PROJECT_NAME=dspace docker compose up -d
cd ..
cd ..
cd DSpace/
1087  docker compose -f docker-compose.yml -f docker-compose-cli.yml run --rm dspace-cli create-administrator

http://localhost:8080/server/api
http://localhost:4000
