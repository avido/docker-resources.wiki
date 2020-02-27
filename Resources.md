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

# Production
https://blog.cloud66.com/9-crtitical-decisions-needed-to-run-docker-in-production/
