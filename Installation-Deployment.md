## Docker Desktop/Engine
Via Docker kun je makkelijk de applicatie deployen,<br> zorg daarom dat je op je machine [Docker Desktop (Windows)](https://www.docker.com/get-started/) of [Docker Engine (Linux)](https://docs.docker.com/engine/install/debian/#install-docker-engine) hebt staat.

De docker compose zal gebruik maken van de volgende images:
* PVWEE-frontend [[GH](https://github.com/PVW-EnergieEducatie/PVWEE-frontend)|[PKG](https://github.com/PVW-EnergieEducatie/PVWEE-frontend/pkgs/container/pvwee-frontend)]
* PVWEE-carousel [[GH](https://github.com/PVW-EnergieEducatie/PVWEE-Carousel)|[PKG](https://github.com/PVW-EnergieEducatie/PVWEE-Carousel/pkgs/container/pvwee-carousel)]
* PVWEE-API [[GH](https://github.com/PVW-EnergieEducatie/PVWEE-backend)|[PKG](https://github.com/PVW-EnergieEducatie/PVWEE-backend/pkgs/container/pvwee-api)]
* mosquitto


## Docker compose
de app kan makkelijk deployed worden via Docker compose<br>
Maak een map aan, Bv. `PVWEE`<br>
Voeg de onderstaande file toe<br>
`docker-compose.yml`
```yml
version: '3.1'
services:
  app:
    depends_on:
      - api
    container_name: frontend_app
    image: ghcr.io/pvw-energieeducatie/pvwee-frontend:latest
    ports:
      - 8090:8081
    environment:
      - API_INFLUX_URL=http://<PUBLIC-IP>:5000 # REPLACE WITH YOUR PUBLIC IP
      - AIRTABLE_KEY=<AIRTABLE-KEY>
  carousel:
    depends_on:
      - api
      - mqtt
    container_name: frontend_carousel
    image: ghcr.io/pvw-energieeducatie/pvwee-carousel:latest
    ports:
      - 8089:8082
    environment:
      - MQTT_URL=ws://<PUBLIC-IP>:8885 # REPLACE WITH YOUR PUBLIC IP
      - API_INFLUX_URL=http://<PUBLIC-IP>:5000 # REPLACE WITH YOUR PUBLIC IP
      - AIRTABLE_KEY=<AIRTABLE-KEY>
  api:
    container_name: backend_api
    image: ghcr.io/pvw-energieeducatie/pvwee-api:latest
    ports:
      - 5000:80
    environment:
      - INFLUX_URL=<INFLUX-URL>
      - INFLUX_TOKEN=<INFLUX-TOKEN>
      - INFLUX_ORG=<INFLUX-ORG>
      - INFLUX_BUCKET=<INFLUX-BUCKET>
  mqtt:
    container_name: backend_mqtt
    image: eclipse-mosquitto
    restart: always
    ports:
      - 8885:8885
    volumes:
     - ./mosquitto.conf:/mosquitto/config/mosquitto.conf
```
**Vergeet niet om de enviroment variables aan te passen!**
### MQTT config
zorg ook dat je in dezelfde folder als je `docker-compose.yml` de volgende file hebt staan<br>
`mosquitto.conf`
```conf
listener 8885
allow_anonymous true
connection_messages true
protocol websockets
```

## Launch
Daarna kun je alles opstarten met de volgende command<br>
(zorg dat je CMD in de folder van de docker-compose)
```cmd
$ docker compose pull
$ docker compose up -d
```

Ports:<br>
 `8089` => frontend (app)<br>
 `8090` => frontend (carousel)<br>
 `5000` => API<br>
 `8885` => MQTT<br> 

  