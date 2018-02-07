### Configuration files

Logstash configuration files are located in `/usr/share/logstash/pipeline` 
<br>
The volume of the Logstash containerhas to be mapped accordingly on the host server.
<br>
<br>
i.e.:
<br>
`/srv/logstash/etc:/usr/share/logstash/pipeline`

### Beat plugins

#### Install Beats plugin in logstash

`sudo /opt/logstash/bin/logstash-plugin install logstash-input-beats`
<br>
<br>
Output:
<br>
>`Validating logstash-input-beats`<br>
>`Installing logstash-input-beats`<br>
>`Installation successful`
