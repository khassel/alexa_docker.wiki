### Create new hotword
[Please follow the instructions on the snowboy homepage](https://snowboy.kitt.ai/) and download the pmdl-File, e.g. MyHotword.pmdl

### Update docker-compose file
- edit /alexa/run/docker-compose.yml and replace
	```bash
    #      - ~/alexa/container/wakeWordAgent/Hilde.pmdl:/srv/alexa-avs-sample-app/samples/wakeWordAgent/ext/resources/alexa.umdl
	``` 
  with	
	```bash
          - ~/alexa/container/wakeWordAgent/MyHotword.pmdl:/srv/alexa-avs-sample-app/samples/wakeWordAgent/ext/resources/alexa.umdl
	``` 

### Restart the container
- navigate into your /alexa/run directory and run 
    ```bash
    docker-compose down
    docker-compose up -d
    ```