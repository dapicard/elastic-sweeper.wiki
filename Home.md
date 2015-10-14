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

    ########################### Transport Configuration ###########################
    # Custom elastic-curator configuration to use Transport instead of Node client API
    # transport.client.initial_nodes: ["localhost:9301"]

If the `transport.client.initial_nodes` key exists on the configuration file, elastic-curator will configure a Transport client and it will communicate with the cluster using one of the given nodes. If the key doesn't exist, then elastic-curator will join the cluster as a no-data node using the standard ElasticSearch configuration.

The pros and cons of Transport/Node client can be found here : [Transport client versus node client](https://www.elastic.co/guide/en/elasticsearch/guide/current/_transport_client_versus_node_client.html?q=configure%20client%20node)

## Curator configuration
The curator configuration is a list of indices pattern to close and delete if they are too old. The configuration file can be found at `elastic-curator/conf/curator.yml`. A typical configuration is :

    {
      curator: [
        {
        name: Test 1,
        pattern: "logstash-%{+YYYY.MM.dd}",
        close: 30 days,
        delete: 60 days
        },
      ],
      initialDelay: 5 minutes,
      repeatDelay: 10 minutes
    }

- The `curator` key contains a list of indice patterns to close/delete.
- The `initialDelay` key indicates how many time the curator must wait before launching the first cleanup process.
- The `repeatDelay` key indicates how many time the curator must wait between the end of a cleanup process and the startup of the next one.

The `curator` element must contains these informations :
- The `name` key defines the name of the curator, which will be used in the logs
- The `pattern` is a [Logstash indice pattern](https://www.elastic.co/guide/en/logstash/current/plugins-outputs-elasticsearch.html#plugins-outputs-elasticsearch-index) describing the indice names to match when the curator look upon indices on the cluster. This pattern must match a day-based or a hour-based indice name.
- The `close` key defines the retention delay before closing a matching indice name.
- The `delete` key defines the retention delay before deleting a matching indice name.

All periods/delays can be set using the [joda time word-based period formatter](http://www.joda.org/joda-time/apidocs/org/joda/time/format/PeriodFormat.html#wordBased(java.util.Locale)) with the english locale.
## Logging configuration

# Services
## Windows
## Linux