## Instal mysql docker
`docker pull mysql:lastest`

`docker run --name dev-mysql -e MYSQL_ROOT_PASSWORD=pass123 -d mysql:latest`

## Install phpmyadmin docker
`docker pull phpmyadmin/phpmyadmin:lastest`

`docker run --name dev-phpmyadmin -d --link dev-mysql:db -p 8081:80 phpmyadmin`

## Access 
http://localhost:8081