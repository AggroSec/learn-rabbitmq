# learn-rabbitmq

run this command to get the docker image running for rabbitmq. might have to install docker at home computer

```bash
docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.13-management
```