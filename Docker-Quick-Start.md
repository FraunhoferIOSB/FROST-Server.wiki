# A Docker quick-start tutorial

If you have docker and docker-compose

1. Download our [docker-compose](https://raw.githubusercontent.com/FraunhoferIOSB/FROST-Server/master/docker-compose.yaml) file:

    ```wget https://raw.githubusercontent.com/FraunhoferIOSB/FROST-Server/master/docker-compose.yaml```

2. Start the server with docker: `docker-compose up`
3. Browse to http://localhost:8080/FROST-Server/
4. Click `Database Status and Update`
5. Click `Do Update`
   You now have an initialised, empty database.
6. Fetch a json file with some [demo entities](https://gist.githubusercontent.com/hylkevds/4ffba774fe0128305047b7bcbcd2672e/raw/demoEntities.json):

    ```wget https://gist.githubusercontent.com/hylkevds/4ffba774fe0128305047b7bcbcd2672e/raw/demoEntities.json```

7. Post it to the server:

    ```curl -X POST -H "Content-Type: application/json" -d @demoEntities.json http://localhost:8080/FROST-Server/v1.0/Things```

8. Browse to http://localhost:8080/FROST-Server/v1.0
9. Enjoy!
