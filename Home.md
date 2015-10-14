Welcome to the elastic-curator wiki!

# Get Started
Download an elastic-curator distribution zip from ...


Unzip it.


Launch it using the given scripts :
 - <code>elastic-curator/curator.sh</code>
 - <code>elastic-curator/curator.bat</code>

It will use by default the configuration contained in <code>elastic-curator/conf</code>.
The logs will be sent to <code>elastic-curator/logs</code>.
By default, the curator will look upon indices named <code>logstash-%{+YYYY.MM.dd}</code> ; it will close the 30 days old indices and delete the 60 days old ones.

# Configuration
## ElasticSearch configuration
elastic-curator can work with ElasticSearch by two ways : 
- by starting a client node
- by using the Transport API
The client node configuration is the standard one, as it is described in the ElasticSearch documentation. The elasticsearch.yml used to configure the client node is located on <code>elastic-curator/conf/elasticsearch.yml</code>.

### Transport client
The Transport client configuration uses the elasticsearch.yml file located on <code>elastic-curator/conf/elasticsearch.yml</code> ; but it requires some custom keys to configure the Transport endpoints to use :

<code>
########################### Transport Configuration ###########################
#### Custom elastic-curator configuration to use Transport instead of Node client API
#### transport.client.initial_nodes: ["localhost:9301"]
</code>
## Curator configuration
## Logging configuration

# Services
## Windows
## Linux