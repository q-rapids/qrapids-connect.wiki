Connectors in the Q-Rapids solution are based on Kafka Connect.

Here we provide a short example of a SourceConnector for Sonarqube (https://github.com/q-rapids/qrapids-connect/tree/master/src/main/java/connect/sonarqube)

This connector reads all static code analysis measures (e.g., cyclomatic complexity of files/directories/projects) and quality rules (e.g., from the Sonarway default quality profile) from the API of SonarQube. The information is accessed by several HTTP request (e.g., SONARQUBE_URL/api/measures/component_tree?metricKeys= ...
This is done from the poll() method in SonarqubeSourceTask.java

In summary, to make a connector there are five steps:
1. Get the data from your data source, you'll find an example [SonarqubeApi.java](https://github.com/q-rapids/qrapids-connect/blob/master/src/main/java/connect/sonarqube/SonarqubeApi.java).
2. Think about a schema for your data (how data ist loaded into kafka), for example [SonarqubeSchema.java](https://github.com/q-rapids/qrapids-connect/blob/master/src/main/java/connect/sonarqube/SonarqubeSchema.java)
3. Create a Connector class, that is responsible for managing the copying of data between Kafka and another system, like in [SonaqubeSourceConnector.java](https://github.com/q-rapids/qrapids-connect/blob/master/src/main/java/connect/sonarqube/SonarqubeSourceConnector.java)
4. Create a task, that does the actual work of copying the data, like in [SonarqubeSourceTask.java](https://github.com/q-rapids/qrapids-connect/blob/master/src/main/java/connect/sonarqube/SonarqubeSourceTask.java)
4. Provide configuration to your Connector and your Worker tasks, e.g. [SonarqubeSourceConfig.java](https://github.com/q-rapids/qrapids-connect/blob/master/src/main/java/connect/sonarqube/SonarqubeSourceConfig.java)

For extensive documentation on how to create Kafka connectors, check out the [Connector Developer Guide](https://docs.confluent.io/current/connect/index.html)