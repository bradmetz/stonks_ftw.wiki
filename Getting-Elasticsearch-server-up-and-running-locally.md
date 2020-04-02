Once I got Elasticsearch to run on my old hardware, I wanted to make the service available on my local network.  I tried adding network.host: 0.0.0.0 to the config but it seems that this option needs to be used in combination with host discovery within a cluster.  I am not running a cluster.  

The option I ended up using was the http.host: 0.0.0.0 option.  I did no change the default elastic port from 9200 so quick curl check from my laptop:

`curl http://192.168.0.19:9200`

Gets response:
```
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
```

Perfect.  Now to put this to some use.