Connectors in the Q-Rapids solution are based on Kafka Connect.

Here we provide a short example of a SourceConnector for Sonarqube (https://github.com/q-rapids/qrapids-connect/tree/master/src/main/java/connect/sonarqube)

This connector reads all static code analysis measures (e.g., cyclomatic complexity of files/directories/projects) and quality rules (e.g., from the Sonarway default quality profile) from the API of SonarQube. The information is accessed by several HTTP request (e.g., SONARQUBE_URL/api/measures/component_tree?metricKeys= ...
This is done from the poll() method in SonarqubeSourceTask.java

In summary, to make a connector there are 
1. Get the data from your data source (in the example SonarqubeApi). 

For extensive documentation on how to create Kafka connectors, check out the [Connector Developer Guide](https://docs.confluent.io/current/connect/index.html)