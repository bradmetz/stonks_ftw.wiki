# Elasticsearch and old hardware

My current hardware setup consists of my new Dell G5 laptop and my older desktop (Phenom II x6, 16GB ram, lots of storage).  

I got my ELK stack up and running on my old server which has allowed me to learn a bit about the setup and administration of the core ELK stack components.  The main issue I ran into on the old hardware was the lack of support for the SSE 4.2 instruction set.  Trying to debug this was not completely trivial with the default setup of elasticsearch.  I did find this somewhat frustrating to start but it also shows my lack of experience managing services on a linux system in general.  

So for an OS I am running various version of debian/ubuntu derivatives so I am using systemd and systemctl to manage services on both machines.  Elasticsearch by default does not log to journalctl so when I attempted to start my elasticsearch service using `sudo systemctl start elasticsearch.service` found in a number of articles including the one I worked from here : [Helpful Elastic setup link](https://www.elastic.co/guide/en/elasticsearch/reference/7.6/deb.html).

`Job for elasticsearch.service failed because the control process exited with error code.
See "systemctl status elasticsearch.service" and "journalctl -xe" for details.`

This failed.  The command to start the service simply tells you that the command failed but does not provide any indication as to why.  I check my `journalctl -xe` but nothing there.    

The key point in the above article that I missed the first time was the fact that elasticsearch logging to journactl needs to be manually enabled as follows:

`By default the Elasticsearch service doesn’t log information in the systemd journal. To enable journalctl logging, the --quiet option must be removed from the ExecStart command line in the elasticsearch.service file.`

Awesome.  Helpful.  So I changed the setting to actually log what is going on and I discover this:
`Exception
org.elasticsearch.ElasticsearchException: Failure running machine learning native code. This could be due to running on an unsupported OS or distribution, missing OS libraries, or a problem with the temp directory. To bypass this problem b
y running Elasticsearch without machine learning functionality set [xpack.ml.enabled: false].`

Ok, so from this I now know that my elasticsearch service is not starting because my processor on my old server does not support the SSE4.2 instruction set and this instruction set is required to run the ml (machine learning) modules in elasticsearch.  Well that explains that.  It also explains why the elasticsearch service ran with no issues my laptop (it has an i7 9750H).  So at this point I am not sure how much of a show stopper the lack of the ML functionality will be but I at least know how to get this up and running on the server.  I just need to disable the ml module on elasticsearch by doing the following:

elasticsearch yaml location: `/etc/elasticsearch/elasticsearch.yml`

`set xpack.ml.enabled to false in the elasticsearch.yml file`
[Source](https://www.elastic.co/guide/en/elasticsearch/reference/current/ml-settings.html)

Added the xpack.ml.enabled: false line to the end of the config.  

Ok, lets try and start this up again. `sudo systemctl start elasticsearch.service` 

`● elasticsearch.service - Elasticsearch
   Loaded: loaded (/usr/lib/systemd/system/elasticsearch.service; disabled; vendor preset: enabled)
   Active: active (running) since Thu 2020-04-02 08:10:44 EDT; 11s ago
     Docs: http://www.elastic.co
 Main PID: 3881 (java)
    Tasks: 74 (limit: 4915)
`
And success... I think.  Quick check with url `http://localhost:9200` 

Response:
`
{
  "name" : "carpserver",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "zLZfgWMGSwqGkYYaZkLIqg",
  "version" : {
    "number" : "7.6.1",
    "build_flavor" : "default",
    "build_type" : "deb",
    "build_hash" : "aa751e09be0a5072e8570670309b1f12348f023b",
    "build_date" : "2020-02-29T00:15:25.529771Z",
    "build_snapshot" : false,
    "lucene_version" : "8.4.0",
    "minimum_wire_compatibility_version" : "6.8.0",
    "minimum_index_compatibility_version" : "6.0.0-beta1"
  },
  "tagline" : "You Know, for Search"
}
` 

And good to go!  So lesson learned, be aware of old hardware and make sure logging is always on by default as you learn new platforms!  



