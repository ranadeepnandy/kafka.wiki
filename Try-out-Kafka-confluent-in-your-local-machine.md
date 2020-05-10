If you like to quickly set up the kafka instance in your local machine and understand the technicalities...
The confluent platform is best suited for linux and MacOS environments, and if it is run on windows then some configuration needs to be changed.
The confluent package can be downloaded from [Windows patch - Confluent](https://github.com/mduhan/confluent-windows-5.0.1)

## A simple setup of one broker in a cluster and using the console connectors for publish/subscribe message to the kafka topic.

Start the Zookeeper|
zookeeper-server-start.bat ../../etc/kafka/zookeeper.properties

Start the kafka Server|
kafka-server-start.bat ../../etc/kafka/server.properties

Create the topic|
C:\kafka2\bin\windows>kafka-topics.bat --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test-topic1

List the topic|
kafka-topics.bat --list --zookeeper localhost:2181

Publish message to the topic (using the console connector)|
kafka-console-producer.bat --broker-list localhost:9092 --topic test-topic1

Consume message from the topic (using the console connector)|
kafka-console-consumer.bat --bootstrap-server localhost:9092 --topic test-topic1 --from-beginning

## Using the Rest connector in Windows

The rest connector is available in the Confluent package as shell scripts, to run in windows use the base class (java version 8 is used).
java -Xmx256M -server -XX:+UseG1GC -XX:MaxGCPauseMillis=20 -XX:InitiatingHeapOccupancyPercent=35 -XX:+DisableExplicitGC -Djava.awt.headless=true -Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Dlog4j.configuration=file:C:/kafka2/etc/kafka-rest/log4j.properties -cp .;C:/kafka2/share/java/kafka-rest/*;C:/kafka2/share/java/confluent-common/*;C:/kafka2/share/java/rest-utils/*;C:/kafka2/share/java/kafka-rest/* io.confluent.kafkarest.KafkaRestMain C:/kafka2/etc/kafka-rest/kafka-rest.properties

After you start the rest connector; publish message using any rest client like chrome to the url 
http://localhost:8082/topics/test-topic1
Use content-type as application/vnd.kafka.json.v2+json
Use accept as application/vnd.kafka.v2+json
Use sample json data data as {"records":[{"value":{"Test AAA":"Test BB"}}]

The data streams can be seen in the consumer console.

### Documentation Links - 
[Confluent Documentation](https://docs.confluent.io/current/quickstart/index.html?_ga=2.35746087.687204411.1588947157-1652427540.1588067577&_gac=1.216391268.1588947580.Cj0KCQjwhtT1BRCiARIsAGlY51IU_23AJTg5N1AdtX0j5lDngXtcbVt-wl9IHNz8lQL7r3QjGgR6kMwaAuHeEALw_wcB)
 










