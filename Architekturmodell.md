# Erste Iteration ![](https://user-images.githubusercontent.com/36820088/57453675-4701a980-7267-11e9-9d97-23e302e9c180.jpeg)

# Zweite Iteration ![](https://user-images.githubusercontent.com/36820088/57453773-83350a00-7267-11e9-9239-418a82fd2d28.jpeg)

# Dritte und Finale Iteration ![](https://user-images.githubusercontent.com/36820088/57453816-a495f600-7267-11e9-906f-51a9d36d8ba1.jpeg)

## Beschreibung des Modells

Der Client benutzt ein Front-End Interface. Das Front-End ist mit dem Server über Websockets verbunden, weil diese für real-time Applikationen der gängige Standard ist. Das Kommunikationsmodul ist verbunden mit dem externen Service der Telegram API und einer E-Mail Schnittstelle. Das Telegram API benutzt das MTProto Protokoll für den Transport der Daten. Die E-Mails werden standardmäßig über SMTP übertragen. (Synchrone Kommunikation)
Durch das Kommunikationsmodul, kann auf verschiedene Events (Queue's) subscribed werden, um Informationen zu Wetter,Verkehr und/oder Unwetter gefahren, zu erhalten.Die Kommunikation mit RabbitMQ wird über das AMQP Protokoll übertragen.(Asynchrone Kommunikation) Das Back-End Data Service kriegt die Informationen von den externen Webservices (OpenWeatherMap, Here Map API, DWD API) und pusht die Informationen in die jeweiligen Queue's. Der Nutzer kann auf jeweilige Queue's subscriben und kriegt die Informationen von der Queue über das Kommunikationsmodul.