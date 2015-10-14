Welcome to the elastic-curator wiki!

# Get Started
Download an elastic-curator distribution zip from ...


Unzip it.


Launch it using the given scripts :
 - <code>elastic-curator/curator.sh</code>
 - <code>elastic-curator/curator.bat</code>

It will use by default the configuration contained in <code>elastic-curator/conf</code>
The logs will be sent to <code>elastic-curator/logs</code>
By default, the curator will look upon indices named <code>logstash-%{+YYYY.MM.dd}</code> ; it will close the 30 days old indices and delete the 60 days old ones.

# Configuration
## ElasticSearch configuration
### Node client
### Transport client
## Curator configuration
## Logging configuration

# Services
## Windows
## Linux