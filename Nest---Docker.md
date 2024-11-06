yml configurado para conexión con mongodb

version: '3'

services:
    db:
      container_name: mean-db
      image: mongo:5.0.16
      volumes:
        - ./mongo:/data/db
      ports:
        - 27017:27017
      restart: always
        
--tener en cuenta las tabulaciones 

si se llega a tener este mensahe de empty compose file -> es porque no esta con las tabulaciones correctas y docker no encuentra información 
comando para correrlo desde visual code => docker compose up -d

Backend

para correr el backend comando -> npm run start:dev





