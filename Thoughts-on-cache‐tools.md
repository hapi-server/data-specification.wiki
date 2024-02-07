**Purpose of cache-tools:**  
- Allows exploration of the cache:  
    • What is the remote source of the data in my cache  
    • What data (parameters) is in my cache  
    • What are the time specifics of the data in my cache-tools  
        ◦ How old is the data in my cache  
        ◦ What are the time spans (or gaps) in my cache  
    • What is the serialization format of my cache (bin, csv, json, …)  
    • How much disk space does my cache take up  
        ◦ Arranged by parameters  
        ◦ Arranged by time  
    • What is the historical log of the data (where was it extracted and when)  
- Allows extraction of data from the local cache or the remote source  
    • Utilize the local cache for time that falls within some time range  
    • Utilize the remote source for time that falls within some time range  
- Allows flushing the cache  
    • Flush by some time range (remove stale data, too recent data)  
    • Flush by parameters (possibly by some corresponding constraints?)  
    • Flush by remote source  
  
**Audience (of users):**  
- Researchers that want to package or publish their cache (prepare for DOI?)  
- Scientist that want consistent data for studies with adjusted parameters  
- Scientist that want latest data for studies using consistent parameters  
- Software developers that will utilize this as a component in their software package  
	→ Note these “users” will lead to high level “use case” options  
- Limited network – no pulling of data (performance)  
  
**High level “use case” options:**  
These high level options should be strictly composed of lower level options. These options allow for common use cases without the need to specify or be knowledgeable of the lower level options. Note that the high level use case option essentially provides defaults but those defaults can be overridden by the specification of lower level options (after the user case option). The pattern is: --use-case-<name-of-the-case>  
  
--use-case-latest:  
	~~This tells cache-tools to always attempt to get the latest data from the remote source, and  
 	only if not available, then resort to the local cache.~~  
	This tells cache-tools to only attempt to get the latest data from the remote source   
--use-case-timeout: <aTimeoutValue>:  
	This tell cache-tools to always resort to the local cache, as long as the data is newer than the  
 	timeout value. Otherwise if older (or not available) go pull from remote.   

--use-case-offline:
	This tells cache-tools to always resort to the local cache~~, and if there is no data there then pull  
 	from the remote source.~~  
  
  
**Options to specify the HAPI endpoint:**  
These options allow the user to specify the remote HAPI data end point or a HAPI server specification. There are two (mutually exclusive)  mechanisms for specifying the HAPI address:  
[1] You give it the fully qualified: --url argument  
    or  
[2] You give it the --server argument along with a combination of –dataset, --format, --parameters, --start, --stop  
  
--url <url>:  
	URL to the HAPI data endpoint. This argument is not compatible with args: {--server,  
        --dataset, --format, --parameters, --start, --stop}  
--server <server>:  
	URL to the HAPI server.  
--dataset <dataset>:  
	Target dataset from the HAPI server.  
--format=<format>:  
	HAPI stream serialization format. Values: BIN, CSV, JSON  
--parameters <parm>…:  
	Target parameters from the HAPI dataset.  
  
--start <time>:  
	The start time (of the HAPI data).  
--stop <time>:  
	The stop time (of the HAPI data).  
  
  
**Options to control HAPI modification mode:**  
When you use cache-tools, what is the default modification mode? Should it apply changes by default or should it be explicit?  
Some arguments:  
--dry-run vs --execute  
  
--dry-run:  
	This tells cache-tools to not alter the cache, but rather does a trial run showing the actions it  
	would take.  
--execute:  
	By default cache-tools will perform a “dry run” and thus will not modify the cache. This option  
        will cause the cache-tools to perform any (modification) rather than just preview  
  
  
**Options to configure HAPI logging:**  
These options control what is logged to stdout / stderr.  
  
--help, -h:  
	Display this help message  
-- verbose, -v:  
	Controls the verbose level. Specify multiple times to increase verbosity.  
--warn-remote-fail: <all, off, error-codes, ...>  
--warn-remote-unavailable:  
--warn-remote-timeout:  
	Warns the user if there was a failure (unavailable, timeout, access denied) to access to the  
 	remote source. By default this option is set to ‘all’.  
--warn-cache-stale: <all, off, ...>  
	Warns the user if the local cache is stale and will be updated. By default this option is set to  
 	‘off’.  
