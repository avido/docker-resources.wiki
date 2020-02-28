# Mysql 

https://medium.com/@backslash112/start-a-remote-mysql-server-with-docker-quickly-9fdff22d23fd

Import mysql dump to docker instance\
`docker exec -i mysql_container mysql -uroot -psecret mysql < db.sql`


# Container related
Show containers\
`docker ps -a`

Stop All containers\
`docker container stop $(docker ps -a -q) -f`

Remove inactive/quitted containers\
`docker rm $(docker ps -a -q) -f`

Remove docker container with volumes (if passwords changed for mysql and you can't login this mostly helps)\
`docker-compose rm -v`

Prune everything...\
docker system prune --volumes

# Production
https://blog.cloud66.com/9-crtitical-decisions-needed-to-run-docker-in-production/

https://nickjanetakis.com/blog/docker-tip-55-creating-read-only-containers


# Useful commands

https://dev.to/aduranil/10-docker-compose-and-docker-commands-that-are-useful-for-active-development-22f9?utm_source=additional_box&utm_medium=internal&utm_campaign=regular&booster_org=