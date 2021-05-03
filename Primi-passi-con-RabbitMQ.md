Il server Rabbit è deployato su un app Heroku - test-client-rabbitmq - sotto lo spazio Heroku accessibile con le seguenti credenziali:<br>
EMAIL: pierpaolo.pdd@gmail.com<br>
PASSWORD: Pierpaolo1989NA?<br>
<br>
Il progetto pubblica un messaggio sulla coda denominata "hello", definita durevole(quindi i messaggi non si perderanno in caso di crash del server).<br>
Per poter testare l'invio del messaggio, una volta runnato il progetto come spring boot app, inserire il seguente link da browser:<br>
http://localhost:8080/producer?name=ciao&id=1<br>
Se la connessione è ok, comparirà il seguente messaggio:<br>
Message sent to the RabbitMQ Successfully
<br>
E' possibile modificare alcuni dei parametri della configurazione Rabbit all'interno del file application.properties come ad esempio nome coda, routing ed exchange:<br>
<br>
heroku.rabbitmq.exchange=javainuse.exchange<br>
heroku.rabbitmq.queue=hello<br>
heroku.rabbitmq.routingkey=javainuse.routingkey




