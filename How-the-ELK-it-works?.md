### Goal: centralize server logs in a nice GUI to monitor and debug incidents

In order to do so, we need to set up a bunch of things:
1. a forwarder (or shipper) to send the logs
2. a log parser to format the logs evenly
3. an indexer to store and index the logs
4. a search engine to quickly find the relevant information
5. a GUI to display the result and build graphs and visualizations

So here is how it works:
<br>
<br>
![elastic_stack](https://github.com/Alexandre-Guth/Elastic-Stack-FileBeat-Logspout/blob/master/img/elastic_stack.png?raw=true)

<p align=justify><b>Beats</b> are forwarders, there are different kind depending of your needs. We used **FileBeat** to ship the most common logs. We also tried MetricBeat but we found it extremely greedy resources-wise.
<br>
We aslo used <b>Logspout</b> to ship the containers logs. There is a <b>DockBeat</b> in beta version but it is not yet as efficient as Logspout.
<br>
You can add tags and fields to your logs directly from the forwarder. It helps a lot when it comes to parse the logs.</p>

<p align=justify><b>Logstash</b> is a powerful tool to parse logs. It also acts as a buffer before indexing. You can send directly the logs to the indexer but it is considered as a better practice to use Logstash to avoid the loss of information in case of unavailability of the indexer.
<br>
Logstash allows you to set up multiple filters in a pipeline to enrich your data with fields and tags. The most powerful is the <i>grok filter</i>, it takes some practice to get into the syntax but thankfully there is a grok debugger in the Kibana's development tools.</p>

<p align=justify><b>Elasticsearch</b> is the muscle of the Elastic Stack. It is the indexer and the search engine as well. Elasticsearch needs a Java environment appropriately configured to run properly. Also, it is advised to install it bare metal to avoid performance issues. 
<br>
There is no recipe to scale an elastic cluster, you basically have to experiment it and be ready to lose nodes before achieving the right configuration. The good thing is that it is really elastic and scaling up is not a problem. 
<br>
Logstash sends the logs to Elasticsearch in JSON format. There are called document in Elasticsearch vocabulary. Documents are stored in indices. Those indices are divided in shards which are replicated. Here is a quick drawing I made to visualize the indices structure:</p>
<br>

![elasticsearch_index](https://github.com/Alexandre-Guth/Elastic-Stack-FileBeat-Logspout/blob/master/img/elasticsearch_index.png?raw=true)

For instance: 
![elasticsearch_document](https://github.com/Alexandre-Guth/Elastic-Stack-FileBeat-Logspout/blob/master/img/elasticsearch_document.png?raw=true)

<p align=justify><b>Kibana</b> is the end-user graphic interface. You can search the indexes, save your searches, display the results with graphs, visualizations, dashboards. The limits are your imagination.
<br> 
Elastic provides a good amount of webinars to get started and the elastic crew is very supportive.
<br>
Here are few webinars you can register to get started with Kibana visualizations:</p>

https://www.elastic.co/webinars/kibana-made-simple

https://www.elastic.co/webinars/kibana-101-get-started-with-visualizations

https://www.elastic.co/webinars/creating-custom-kibana-visualizations

### Source:

https://www.elastic.co/guide/index.html