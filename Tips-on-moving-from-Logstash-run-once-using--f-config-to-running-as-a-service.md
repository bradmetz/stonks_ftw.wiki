# Moving from Logstash -f to Logstash service

Logstash offers a pretty slick way to load data into a number of backends including elasticsearch.  I developed a number of pipeline configs to load my various stonks data sources into my elastic instance and this seemed to work relatively flawlessly.  But I wanted to move away from running the logstash jobs manually by making logstash watch the dataset files and update elastic whenever new records are available.  Should be pretty straightforward since this is what logstash is for.  However, I did run into a few gotchas when I made the move from standalone manual run to logstash as a service.  

## Running logstash as a service
This basically works the same as running kibana or elasticsearch as a service.  You just need to start the service using:
`sudo systemctl start logstash`
Notice there are no config parameters in the command line.  These are set elsewhere and this is where it gets interesting.  

## How logstash service finds your pipeline configs
### conf.d
In order to make your configs available, logstash will start by looking in `/etc/logstash/conf.d` for all pipeline configuration files with extension `.conf`.  So my first thought is if I throw all my configs in here and start up the service, this should work right?  I mean the output indices are specified in the configs and logstash will automatically handle since_db file creation (more on this later).  So lets give it a go.  

Because I don't want the entire dataset reloaded every time the service runs, I took out the `sincedb_path = '/dev/null'` line.  This will force logstash to keep track of changes it has seen for each pipeline and update new records as they are produced.  

Fun fact, this does not work if you are trying to setup multiple pipelines.  What I noticed was all three of my target indices in elasticsearch were receiving the same number of records.  This is strange because the dataset sizes are vastly different.  Upon further review, logstash was populating ALL records into ALL indices.  This resulted in a complete mess. New fields were being added to existing indices, records were failing on ingest because of type errors and all my indices wound up being useless in the end.  This may be a case for not having automatic index creation enabled in elasticsearch.   

Lesson learned:  conf.d directory is fine if you are running a single pipeline logstash process but if you are running multiple pipelines and you want to do it in a single logstash process instance, this is not the way to do it. 

### pipelines.yml
Apparently supporting multiple pipelines in a single logstash process instance is a relatively new feature.  Prior to this feature you would have had to run multiple logstash process instances.  I can understand why the designers may have wanted to do this.  A one-to-one relationship between pipelines and processes makes sure one bad pipeline does not take down everything.  However, then you need to manage all these processes each with their own configs and that seems like a pain.  Enter pipelines.yml.  By default, logstash runs with a single pipeline (main) configured by conf files in conf.d (see above).  However, you can define multiple pipelines by adding entries to the pipelines.yml file indicating where the configs reside as well as a number of other configurations on a per pipeline basis.  This is great because it manages all the sincedb entries for each pipeline and it allows output to multiple indices.  So, to configure my pipelines, I added the following lines to `/etc/logstash/pipelines.yml` file:
```
-pipeline.id: stonks_div
  path.config: "<project path>/pipeline/manual_logstash_load_div_history.conf"
  pipeline.workers: 1
-pipeline.id: stonks_price
  path.config: "<project path>/pipeline/manual_logstash_load_price_history.conf"
  pipeline.workers: 3
-pipeline.id: stonks_weekly
  path.config: "<project path>/pipeline/manual_logstash_load_DH_weekly.conf"
  pipeline.workers: 1
```
If you had already started the logstash service, it will automatically pickup the updated config and start loading your data.  Once I added the pipelines.yml file, everything seemed to load up great except then I noticed I was missing records from some datasets and some were missing altogether.  The only other issue I could think of after going through the logstash logs was that during my testing a sincedb file had been created and was causing logstash to ignore most of the dataset.  
### When testing pipelines, be sure to wipe your sincedb files before you start your prod service
Going through the logstash logs I was able to find where the .sincedb files were stored.  As an experiment, I stopped my logstash service, cleared my messed up elasticsearch indices, removed the .sincedb files there generated on one of my previous tests, then restarted my logstash service.  My hope was that this would fix my issues with my dataset in elasticsearch and complete my exercise in getting logstash to continually update my elasticsearch index as I grab my daily updates.  
I started up my logstash service and waited a few minutes.  Went and checked in kibana to see if things were populating properly and success!   
