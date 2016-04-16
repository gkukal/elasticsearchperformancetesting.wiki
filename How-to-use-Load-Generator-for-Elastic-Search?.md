# Type of Load Generators 
This has three types of Load Generators. 
* 
[Load generator with runtime created](https://github.com/gkukal/elasticsearchperformancetesting/blob/master/src/main/java/com/jg/elasticsearch/load/LoadDataToElasticSearch.java)
* [Load data with data read from a file dump] (https://github.com/gkukal/elasticsearchperformancetesting/blob/master/src/main/java/com/jg/elasticsearch/load/LoadDataWithProductionDumpMessages.java)
* [Load Generator to put Search Load] ( https://github.com/gkukal/elasticsearchperformancetesting/blob/master/src/main/java/com/jg/elasticsearch/load/LoadESWithSearchAndAggQueries.java )

# Package it and run it 
    mvn clean install 
* This will create multiple executable running jars.
* Pick the one you want to run. Create a config file for that just like [here] (https://github.com/gkukal/elasticsearchperformancetesting/blob/master/src/main/resources/loadconfig.config) 
Run with this command
 `nohup java -jar -Xms9g -Xms9g LoadDataWithProductionDumpMessages.jar loadconfig.config > log.txt 2> errors.txt & `

***

# Understand the config file & LoadDataWithProductionDumpMessages explained. 
* Load generator which create messages from a file which has real documents as json and also generates data on the fly. 
* 50% of the load generated is through documents created on the fly. You can change the code here to meet your needs. Change class [LogDataMimickProduction here](https://github.com/gkukal/elasticsearchperformancetesting/blob/master/src/main/java/com/jg/elasticsearch/load/LoadDataWithProductionDumpMessages.java)
* The config file is very extensive. See it here [config](https://github.com/gkukal/elasticsearchperformancetesting/blob/master/src/main/resources/loadconfig.config)
* Provide the full path of the file here “loadproduction/path” in the config file.
* Keep the file not very big. Let’s say 1 million docs. Avoid JVM OOM because all the documents will be loaded in memory.
* Change the threads that will ingest data as well as bulk size under section “restclient”
* Under “elasticsearch” you can change parameters of Elastic Search Node
* Under “experiment” section you can change “run_for_seconds” This is the total time of experiments.
* Under “experiment” section  “changeIndexAfter_these_many_seconds” is used to create a new physical index after N seconds.So if experiment runs for 4 hours and you want to create a new physical index after every hour. It will do that. It will use elastic search alias to do that. If you are not interested in this, keep “changeIndexAfter_these_many_seconds” more than “run_for_seconds”
* Section “metricscapture” is for capturing metrics of the client as well as elastic search while the experiment is running.
Metrics are captured through codahale
* Metricscapture - metricssink - graphite - server provides graphite host name where the codahale metrics will be published.
In case you do not have graphite, you can still get metrics as CSV in a folder on local box where script is running. Provide "csvfolder":"/absolute_path_where_metrics_csv_can_be_generated" in that case. Create the root folder. It will create a new folder every time experiment runs.
* “restclient/load/useRouting” : This needs special mention. 
* This adds routing logic to bulk calls.
You need to specify the IP of the primary shard in “elasticsearch/cluster_host_ips”. Just provide one IP. Not multiple here. 
When “restclient/load/useRouting” = true, it picks up the IP from  “elasticsearch/cluster_host_ips” and looks which SHARD number it belongs to and routes all the bulk calls from this script to that shard only. So all bulk calls going from this instance of the script will go to that IP and will stay there. Read more in this blog about routing “Routing to the Rescue( by the way it is smart routing )
* If this ““restclient/load/useRouting” config is missing or false, there is no routing. The default behavior sets in.

`{
  "loadconfig": {
    "experiment": {
      "name": "Log_ES_A10_GK3",
      "Description": "ES",
      "run_for_seconds": 36000 ,
      "changeIndexAfter_these_many_seconds": 10800
    },
    "elasticsearch": {
      "cluster.name": "nameofcluster_change_me",
      "cluster_host_ips": [
        "0.0.0.0"
      ],
      "portnumber":9200,
      "indexName": "index_name_change_name",
      "typeNameOfIndex": "type_name_change_name",
      "numberOfShards":5
    },
    "kafka":{
      "zookeeper":"zkhostname1_change_me:9091,zkhostname1_change_me:9091",
      "fetch.message.max.bytes": 10000,
      "sizeOfBlockingQueue": 300000,
      "groupName":"name_perfLoad"
    },
    "loadproduction":{
    	"path":"/absolute_path_to_data_tobe_ingested"
    },
    "restclient": {
      "threads": 2,
      "sleeptimebetweencalls_in_msec":0,
      "overseerthread":true,
      "load": {
        "docs_in_batch": 100,
        "useRouting":true,
        "total_docs_size_in_a_batch_in_MB": 10
      }
    },
    "esnodeclient": {
    },
    "metricscapture": {
      "timeinterval_fetch_seconds": 120,
      "metricssink": {
        "graphite": {
          "server": "graphite_host_name",
          "port": "2003"
        },
        "csvfolder":"/absolute_path_where_metrics_csv_can_be_generated",
        "file": {
          "prefix": "metricsdata",
          "location": ""
        }
      }
    }
  }
}
`