https://github.com/hapi-server/tasks


# Outstanding action items

(These from Bob's meeting with Brian)
* Create a HAPI steering committee and governance structure
* How do we develop a SunPy-like community in the long run?
* Look into more official support from key agencies:
  * See if we can get HAPI development into NASA AOs for Heliophysics tools (Alex Fletcher?). Only route now is not sustainable and relies on connections.
  * White paper for NSF on what it takes to HAPI-fy a data provider and why they should support proposals to do this; this could jump start more NSF involvement; might need new NSF folks who want to support it more...

Others / Eventually:
* talk about USGS variometer data - maybe add a pass through server? SPEADS folks are already ingesting and CDF'ing the data; see details below
  * USGS main site is here: https://geomag.usgs.gov/ws/docs
<details>
Email to Jon about this from SPEDAS developer:

<code>
Here's the base URL we're downloading from:
        $base_url="https://geomag.usgs.gov/ws/algorithms/filter/elements=X&elements=Y&elements=Z&format=iaga2002&type=variation&output_sampling_period=";

And here's the list of variometer sites we're using:

anmo_anmo
casy_casy
ccm_ccm
cola_cola
cor_cor
dgmt_dgmt
dwpf_dwpf
ecsd_ecsd
eymn_eymn
e46a_e46a
e62a_e62a
goga_goga
hrv_hrv
j47a_j47a
kbs_kbs
kev_kevo
kono_kono
ksu1_ksu1
k30b_k30b
k50a_k50a
mbwa_mbwa
mstx_mstx
m63a_m63a
o20a_o20a
pab_pab
p57a_p57a
qspa_qspa
rssd_rssd
r49a_r49a
sba_sba
sfjd_sfjd
spmn_spmn
sspa_sspa
s61a_s61a
t47a_t47a
u38b_u38b
wci_wci
whtx_whtx
wvt_wvt
352a_352a
k62a_k62a
n51a_n51a
n53a_n53a
bouv_bouv
s39b_s39b
t57a_t57a
x48a_x48a
y49a_y49a
154a_154a
456a_456a
midw_midw

We have a cron job at Berkeley that ingests USGS variometer data nightly, converts it to CDF format, and makes it available here:

https://themis.ssl.berkeley.edu/data/themis/thg/l2/variometers/

Hope that helps!

Cheers,
</code>

</details>

# 2026-12-03

Updates:
* 11/23 - met with Madrigal HAPI implementor to discuss metadata specifics, standard conventions for ground mag data, and dataset naming
* 11/23 - Jon attended IHDEA Semantics WG
  * Baptiste presented his work on an ontology effort about to be released with a list of Heliophysics regions
  * https://w3id.org/ihdea/semantics/regions
  * The list will be referenced using a w3id URL (such as the previous line) and then each item in the list (the different region names) also gets a URL which is human readable and machine actionable and interpretable
  * the w3id.org site is really a kind of near-DOI designed fro just such semi-permanent references/links, and it is does a redirect to your standards set
  * **COULD WE USE THIS for our `datasetSchema` definitions?**
  * Also, here is the list of SPASE3.0 external entities they are referencing:
  * https://github.com/HDRLHub/SPASELists
  * Andriy was in attendance and was interested in collaborating on our `datasetSchema` concept
  * I offered to present our schemas to the Semantics WG when we have something ready



# 2026-11-12
* Madrigal server live; we have suggestions for dataset names and data layout since it is ground mag data
* need to revisit use of "tasks" repo for priority task tracking
* Jeremy has Javascript for a landing page that uses `about` content and offers a nice search interface

# 2026-10-29

Topics:
* Draft NOTE submitted to SPASE group that proposes SPASE as an IHDEA standard; HAPI needs to do this
* Jon: Spoke briefly with one SuperMAG person, will meet with Rafael next week
* Catherine: Madrigal HAPI server live!  (will be visible today on main hapi-server.org site)
* Bob: Alexis invited to next week's meeting
* Eelco: two interesting apps with timeline viewer:
  * https://viewer.spaceweather.knmi.nl/?layout=tests/layout_hapi_spectrogram_test.json
  * https://viewer.spaceweather.knmi.nl/?layout=layout_gle77.json
  * (in this server - there is a way to use JSOON citation info to link the data and the paper to what you are looking at)
* Jeremy and Eelco: David Miles interested in HAPI and timeline viewer; meeting tomorrow
* Concentrated HAPI meetings: Nov 10, 9am to 11am ET; Nov 13, 1-3pm ET; focus is getting File Listings across the finish line
* Other HAPI topics (after file listings done!):
  * linkages
  * amalgamator 1:  Bob's student has HAPI to DataFrame:
  * Sandy wrote one too: https://github.com/hapi-server/tools-python
  * additional numeric types:  `float32`; see this discussion: https://github.com/hapi-server/data-specification/issues/285
  * zarr-like features to indicate compression formats in the binary data; one example: compression by specific parameter (each param in it's own block) can make a performance difference (2 sec vs 5 sec, which is significant for interactive clients); we need some tests to try performance benefits; would likely make more difference for higher volume dataset
  * homework for anyone interested in the `float32` issue:  please read the existing discussion in Issue 285 (link above) so we can avoid too much re-hash
  * SPASE wants to add a tensor description and Andriy asked if the HAPI `VectorComponents` mechanism could be expanded slightly to be used for tensors. We did not immediately agree to his proposed changes, so this needs more discussion. There's an ISTP standards meeting soon where tensors will be discussed. Jon will attend to stay in the loop and will report back.
  * need to connect people with ways to leverage AI for HAPI development - things like:
    * the right combo of accoutrements (SKILLS.md files and MCP agents and OpenAPI descriptions, etc) to allow AI easy inroads to accessing HAPI data and creating HAPI readers
    * quickly making new non-HAPI data available via HAPI (maybe we run a test server to which people can submit data and an AI-generated config and it then serves the data via HAPI -- or make this a HAPI server people can run locally on their machine to look at their own data using HAPI client tools)
  * LARGER SCALE ISSUES:  HAPI is now becoming a springboard for other interoperable activities; we need to think about how to increase the activity
  * make a push for NASA to support proposal calls centered on leveraging HAPI for interoperable tools and apps - there are tons of things we can think of, and we can't do them all, so we'd like to advocate that there be a call to which others could propose to expand interoperability via existing standards; maybe include HAPI, SPASE,  ISTP, or other IHDEA working groups, like the coords and semantics working groups too
* Example application where HAPI could enhance interoperability: SpaceTrack web API for TLE-based orbits of lots of spacecraft -- this could be a HAPI server (Eelco has a trial one but did not finish - licensing! and Bob's student did some of this); could we talk to the SpaceTrack person / people; here is Eelco's code for ingesting SpaceTrack TLEs: https://gitlab.com/KNMI-OSS/spaceweather/spaceweather-data-pipelines/-/blob/main/src/sources/spacetrack/tle_orbit.py?ref_type=heads
* update on HamSCI demo and PSWS data - Bob made some code edits and is prepping to hand to Jon to carry forward to Bill; done: data delivery and metadata collection; still needed: conversion of metadata into HAPI catalog and info responses; target is sample HAPI Server for HamSCI 2027 conference; goals: getting metadata right AND getting more folks invested in the HAPI part working generally for HamSCI (need others engaged or at least using it)
* CAS interested in Heliophysics Interoperability; hosting a meting March 4-8, 2027 in Beijing
* Layouts for KNMI Timeline viewer: 
  * content repository: https://gitlab.com/KNMI-OSS/timeline-viewer/content/space-weather
  * spectrogram layout : https://gitlab.com/KNMI-OSS/timeline-viewer/content/space-weather/-/blob/main/public/layouts/tests/layout_hapi_spectrogram_test.json?ref_type=heads
  * docs / tutorial on how to do content-layout (needs some updates - use with caution): https://timeline-viewer-2-1dfd0b.gitlab.io/for-developers/local-development-walkthrough/
  * developer test of API: https://viewer.spaceweather.knmi.nl/standalone.html


# 2026-10-22
* Discuss Sandy's S3 listing. He will modify the cloud catalog response to support a response that is /catalog with info embedded.
* Bob send stub for pass through using new generic python server code
* Target HamSCI 2027 demo of their data in HAPI
* Jon contact about SuperMag
* Bob repo for s3 listing pass through
* Bob email Alexis
* Jon - set up meeting for finishing file listing
* Sandy - modify s3 response so it send /catalog response with info embedded

# 2026-10-15

* Discuss Sandy's S3 listing.
* https://github.com/hapi-server/data-specification/issues/292
* https://github.com/hapi-server/data-specification/issues/293

# 2026-09-10

* SuperMAG - we have drop-in replacement for the existing python server; HAPI server mechanism; needs to be pip installed and set up to start automatically whenever the main server comes up - needs to be part of whatever is starting their primary server; for continuing - need to know when they update the list of stations - we need to detect this or get notified
* Bill E. will be in Dublin - discuss his server and ZIP files there
* Jon will find a pub and a time for us to meet in Dublin (needs wifi)
* HAPI to SPASE - we can now make records;  up to SPASE community to deal with them
* IHDEA executive committee has draft process for establishing a standard; should be adopted soon (maybe at the fall meeting); will require HAPI versions to go through IHDEA approval and add some constraints for us
* Jeremy and Bob will work on an automated way to capture dataset counts at each production server; current counts may be lower due to SuperMAG not being listed
* on ISTP standards telecon: Andriy will be invited to come talk to us so that ISTP vectors and tensors can be represented; HAPI could be expanded to include tensors?
  * see this issue on the ISTP discussion: https://github.com/IHDE-Alliance/ISTP_metadata/issues/35
  * some existing HAPI metadata has tensors: see: MMS2_FPI_FAST_L2_DIS-MOMS



# 2026-09-03
* for an in-person tag-up at DASH, we will not request a specific room at the conference (probably meeting in a restaurant or hotel lobby)and will make sure to have WiFi for remote people 
* SuperMAG: need to check on HAPI server status; our Python side-by-side pass-through server is ready to drop in! There are still issues:  all baseline options return same data, though - this needs to be fixed; also, there is the password issues; HAPI server needs to build start / stop dates eery night (to be able to do better than just start year); current HAPI server inventory only goes through ~2024
* Eelco demonstrated a use of the file listing mechanism he's using in his new HAPI server
* Jeremy reports that their HAPI Server is being put into service soon at GSFC; uses Bob's metadata; some hiccups but shouydl be done soon


Action items:
* Jon - talk to Rafael about HAPI server on the side - we have one ready and have some issues identified; suggest to use web logs for HAPI usage to give usage info to data providers; if they go to passwords only, the HAPI is not an option
* Eelco - add new server in development to the all-dev.json file; see if instructions for adding a new server to this list of development servers makes sense
* Jon - prep some slides about HAPI for DASH so the team can review

# 2026-08-20

## Discussion
* testing - more needed for SPEDAS and PySPEDAS (UCalgary server is revealing that not all data structures are supported)
* testing of clients could be more systematic; HAPI team could take up some testing roles to help clarify client issues; maybe some language specific test codes for clients (Python, Java, IDL, JavaScript, Julia, R); PySPEDAS has an automated test suite, so they just need a few more HAPI tests in there; issue is that many clients do only CSV; note: our Python client only recently supported gzip streams and Autoplot supports that definitely


# 2026-08-13

Updates:

* COSPAR:
  * SWE server
  * additional HAPI server for non-public data
* SuperMAG - working intermittently; project in middle of semi-extended re-vamp
* Madrigal - Bob showed his new generic server;l they need sub-chunking (some files are 4 GB); they are spending a lot of time on metadata still
* UCalgary server - has HAPI up and running, and we've added to production server list
* heat map code could be extracted from HAPI plot
* new NSF proposal opportunity; could include MCP server and more automated ways to add HAPI to existing data
* CDAWeb almost working now - about ready for an SPA newsletter announcement
* next week - finish pull request from last week

Actions:
* Jon: reach out to SWE folks to see if they are willing for us to advertise their publically accessible HAPI Server; also, that server needs a tweak since it defaults to JSON whereas the spec says CSV should be the default


Topics:

* images at UCalgary server - let's explore with them how they do this; could they use the FileListing mechanism?
* need for file-saving (chunking or caching?) HAPI client to assist with people who want to save data only available via HAPI
  * the Eurpoan SWE team needs this - they like to ingest data for their own use, and when data they need is only available via HAPI, they have to request chunks (usually daily) and then they save it out in their own formats for continued, internal, efficient use
* file listing - need to keep this going - people would find this useful
* IHDEA event list standard - also slowing down waiting for funding to come through
* IHDEA semantics working group - intermittent meetings so my tracking of progress is intermittent
* added text to spec to resolve issue # 289 about not being able to reach the last data point since stop is exclusive



# 2026-07-16

## agenda items

* datasets that came up at GEM
  * AMPERE PI has a HAPI server in development; wants to serve data from Zenodo so that each data has a DOI; told him to try the validator, which he had not heard of
  * Aurorasuarus developer (L. MacDonald) wants a HAPI server
  * dataset of combined mag data at L1 (from many S/C) by S. Raptis; he is open to having it served by HAPI
  * SuperMAG PI was told by some:  "keep that HAPI server up!"
  * ELFIN data (CubeSat from Berkeley) is in CDAWeb but not HAPI; make contact about serving data?
  * ESCAPADE (Heliophysics mission to study Mars magnetosphere) Project Scientist is S. Curry)
  * multiple students asked about data from the PPI node:  MESSENGER, and also 
* Other GEM notes
  * gave a HAPI overview  at my poster to M. Sharma, NSF Space Weather Program Director; also talked to her after her agency presentation
  * think about starting to host more tutorial activities showing how to leverage HAPI
  * still need killer clients - compelling capabilities enabled by HAPI (data amalgamator, image filtering)
  * had some intermittent errors trying to plot on hapi-server.org/servers when getting MESSENGER MAG data from CDAWeb (date: 2012-02-11)
  * need a lot of HAPI demos ready to go for various types of people that I end up talkig to
  * need to track and pursue a lot more proposal opportunities; could start pursuing other NSF GEO areas, like earthquakes and streamflow; could make a mechanism for stuffing data into a cloud environment, and serving it via HAPI (could be good for small projects)


# 2026-07-02

* main content of this meeting was continued discussion about File Listings in HAPI; decided to cal it Resource Listing, and emphasizing URIs must be data-centric only (not `mailto:` etc); also Resource Listing and the related Availability Info don't need to inherit from a common base; more discussion to follow on Monday at noon Eastern (meeting at old time for next week)
* we accepted Shawn's PR from Feb about PHEP 3 from PyHC, which introduces a YAML file that does a dependency compliance with PyHC at every check-in; if this gets annoying, we can simply delete the YAML file; Jon endeavours to keep up with this in support of PyHC compliance
* SuperMAG - Bob has list of things we have noticed about the native SuperMAG API - a list of FYI things we've noticed or tweaks that might be useful; some crunchy science topics could also be discussed with PI (e.g., declination from IGRF or from data?)


<details>

<summary>More heavily edited than usual AI Summary for July 2, 2026 meeting</summary>

## Quick recap

The team discussed the need to clean up and reorganize tutorial materials developed for the 2024 PyHC Summer School and now available in HelioCloud (as part of the science_tutorials content made available to all new HelioCloud users). Jon and Sandy want to remove cached data files to reduce the footprint of the HAPI content. Bob mentioned that removing cache files won't break anything (but save the .txt file in the hapicache directory or rename it, since it has solutions to the tutorial exercises!) The team reviewed and approved a pull request from Shawn for PyHC compliance checking, agreeing it would provide informative alerts about dependency conflicts without requiring immediate action, and the now-present YAML file that does compliance checking can just be removed if the compliance checks get too noisy. Much of the meeting was an extensive discussion about the specification / requirements for a File Listing capability, which is linked to the desired Data Availability capability. There was discussion about how to properly define and constrain URI references to ensure they only apply to data-centric resources rather than general URIs (which can include even email addresses). The conversation ended with plans to continue the file listing and availability discussions in a follow-up meeting scheduled for Monday.

## Action items

Jon: Meet with SuperMAG devs and leader discuss SuperMag issues and provide feedback on their ongoing re-mastering of SuperMAG; Bob to send a list of lightly edited SuperMAG issues we have noticed

Bob: Send Jon a list of issues found with SuperMag's API that they should consider

Jon: Review the AI-generated fix for the HAPI client which supposedly stumbled on nanosecond timing for EPI-Lo data from CDAWeb (Bob tried this with the regular hapuiclient and had no issues, so likely this is the AI not using the right HAPI library for time parsing)

Jon: Clean up the HelioCloud tutorial repository by removing unnecessary cache files while preserving solution notebooks

Jon: Update the file listing documentation to clarify that URIs must point to data-centric resources, not arbitrary URIs like email addresses

Jeremy: Implement catch-all error logging for exceptions in the metadata code to control where error logs are sent

Jon: look at Shawn's approach to making PDFs and / or use AI to improve how we make PDFs for releases of the spec, and in general, to speed up the CI/CD and release process for the spec.


## Summary


### File Listing Feature Implementation Discussion

_(moved this first since it was the most substantial topic of the meeting))_

The team discussed implementing a file listing/resource listing feature with optional fields including start date, stop date, version, size, and modification date. They debated whether to use "file listing" or "resource listing" terminology and agreed to clarify that URIs should only reference data-centric resources rather than general URIs like email addresses. The group decided to constrain the URI field to data-centric resources and make version an optional field for file listings. They scheduled their next meeting for Monday at noon to continue working on the file listing and availability features.


### HAPI Client Made with AI could not parse EPI-Lo data timestamps

Jon will look at the AI generated code to see if there are any updates needed to the hapiclient. Probably not, since a quick check by Bob using the client to read WPI-Lo data was successful.

### Connecting with Grant

A person at APL has a grant to make their mag model for Earth more accessible. We should talk to them about getting that model in HelioCloud and also about making a HAPI interface to the mode output, which is a time-series of mag data around the Earth.


### SuperMAG Issues

Bob and Jon discussed sending a list of issues to the SuperMAG team, as they are engaged in a revamp of SuperMAG capabilities. Bob identified several issues including incorrect data returns, max data request limitations, and HTTP error handling, though most major issues were found to be on their end rather than at SuperMAG. The discussion ended with questions about magnetometer data expertise, since Bob has questions about a specific issue (declination) with the data, and will try to talk to Rafael about it at some point, maybe at a future science meeting like CEDAR.


### HelioCloud Tutorial Content Organization

On organizing tutorial content in HelioCloud, Jon plans to use a branch (created by Peter) in a HC git repo for checking in GEM 2026 tutorial materials. The large (300+ MB) binary files in the HAPI cache directory will not be checked in. A pre-populated cache is useful for summer schools, when lots of students will run the exercises all at once, but not for individual users logging into HC for the first time. Leaving out the binary files addresses concerns about Git repository best practices, particularly regarding large binary files and notebooks. Bob pointed out that notebooks too actually aren't great for Git, since running them adds images and changes, so we are really just using Git as a file storing service anyway, so why worry about it. Ultimately it was decided to remove cached files before checking in to Git.

### PHEP Compliance Workflow Update

Sandy proposed accepting a pull request for PHEP compliance that would add PyHC actions to the workflow to check for compliance without blocking development work. The team discussed the benefits of catching dependency conflicts early and the balance between maintaining up-to-date Python versions versus supporting older versions. Sandy moved to accept the PR with the condition that if it causes issues for developers (too many notifications, etc), they can easily remove the YAML file.

</details>

# 2026-06-18

* SuperMAG - availability is manual and has 1-year granularity only; chunked to percentages by month, somewhere; Bob has inventory analysis code that can update nightly
* [need to add AI notes...]


# 2026-06-01

* Andrew from NCEI
* Review metadata about Python hapiclient in HSSI: https://github.com/Heliophysics-Software-Search-Interface/hssi-claude-agents/blob/main/repos/client-python/hssi_metadata.md
   * fill out HSSI survey? https://tinyurl.com/HSSIFeedback2026



# 2026-05-18

* Update on https://hapi-server.org/meta/relations/INTERMAGNET-aae.jsonld
  * Previously, we were reading the TTL file, and I thought there was extra info added mistakenly. This content makes more sense.
* Do we want to meet with the IHDEA Data Access WG on Oct 4 in Dublin (Sunday afternoon before DASH); need to decide soon to be able to ask for a meeting space;
  * answer: yes, probably 3-5 people for a Sunday WG meeting; would like WG meetings in series not all in parallel
* brief description of IHDEA Data Access WG plans:  survey and more official meetings, seminars to get people on the same page with standard access mechanisms
* new meeting time: we will move this meeting to Thu, 9am Eastern and see how it goes; better time for Europeans
* ideas for future growth of HAPI:
  * look for other funding avenues: NSF opportunities, other foundations, lunar opportunities - especially Heliophysics related ones for lunar surface monitoring (CLPS missions, moon-base layered comms network)

<details>

<summary>Lightly edited AI Summary for May 18, 2026 meeting</summary>

## Quick recap

The team discussed several technical issues with NOAA servers and data
catalog systems, including problems with dataset access and API
functionality that required troubleshooting and further exploration.
They reviewed progress on various data projects, including a large-scale
magnetometer dataset compliance check and the development of a new data
search and retrieval system for HAPI, with discussions about metadata
conversion and space records. The conversation ended with administrative
matters including a schedule change to better accommodate European
participants, review of a data access survey, and exploration of lunar
mission opportunities with focus on communications and data
infrastructure development.

## Next steps

* Bob to contact NOAA regarding missing data sets in catalog
* Bob to add new data center (the Belgian JHelioviewer site) to dev list
* Bob to write email to William Roller about CETA web server
* Jon to move meeting time from Monday noon to Thursday 9am
* Jon to send email to HAPI-news and dev group about new meeting time
* Group -- find way to engage with Alex Fletcher
* Bob to help verify NOAA catalog data sets

## Summary

### NOAA Server Data Access Issues

Jon and Bob discussed issues with a NOAA server that was supposed to add
47 new data sets but is not functioning properly. Jon mentioned that
some data sets are missing or produce errors when accessed, and he
has not contacted server developers. Bob offered to help by running the
data through a verifier and provided an email address for further
inquiry. Jon planned to update his slides for an upcoming PIHC meeting
and invited others to provide feedback or join the presentation. Jon and
Bob discussed issues with the datasets in the NOAA / NCEI catalog. They
found that the server caused the verifier to crash. Jon noted that the
NOAA instance is a significant adaptation of the system to meet
NOAA-specific needs, so there is a chance to learn about how people
tried to deal with HAPI. They agreed that this was an exciting
development but a work in progress that requires further exploration and
handling.

### Dataset Catalog System Integration Discussion

Bob and Jon discussed a catalog containing approximately 1400 datasets
from a Belgian site for JHelioViewer. It uses an older version of the
hapi-serer.org/servers mechanism. They identified a need to meet with
the team responsible for this server to understand its purpose and
relationship to existing systems like JHelioViewer and HelioViewer.
JHelioViewer is a Java client, while HelioViewer is a web app, and they
discussed the potential for collaboration and clarification of these
tools\' roles.

### Data Compliance Project Progress Review

Bob and Jon discussed the progress of the HamSCI project, which needs to
generate metadata from 200 terabytes of data from 18 ground magnetometer
stations. Bob explained that the data includes magnetometer and Doppler
shift data, and mentioned working with Bill E. to generate metadata for
the files. Jon inquired about new data sources, and Bob mentioned
Madrigal and HamSCI, though he clarified that these sources are not yet
active. Bob also noted that HamSCI's progress is being monitored by the
PI (or someone at Univ, of Alabama), who is asking about the timeline
for completion.

### HAPI Data Search Development Update

Jon and Bob discussed the development of a data search system for HAPI.
They mentioned that basic search functionality would be available in a
month or two, and they are working on creating space records for all
HAPI datasets. The metadata conversion process is nearly complete, with
mapping being the final step. They also discussed the new HelioCloud
API, which will allow users to find data through SPASE records. The team
plans to communicate that the current search feature is intended for
power users and is currently in development. Bob explained the
functionality of the search interface is like SQL, noting its lack of a
GUI layer and adequate documentation. He emphasized the need to enhance
the interface by adding features that allow users to constrain search
results and understand the provenance of datasets. Jon acknowledged the
importance of these features and suggested labeling the current version
as a prototype to reflect its preliminary nature.

### Ontologies, AI, and Data Standards

Jon discussed the use of standard ontologies in Turtle files and
mentioned that PyHC, a Python-based system, may not require this
information. He explained the concept of schemas and their role in
providing a standardized representation of data types. Jon also touched
on the use of AI in coding, mentioning that an MCP server could be
helpful for this purpose. Jon concluded by mentioning upcoming events,
including the GEM meeting and the IHDEA Data Access Working Group, and
mentioned that a HAPI-to-SPASE converter is being developed.

### Meeting Rescheduling and Survey Review

The team discussed rescheduling their regular meeting from Monday noon
to Thursday 9am to better accommodate European participants, with
agreement to proceed with this change. They reviewed a survey being
developed for the data access working group to assess interoperability
needs and barriers. The team agreed to meet in-person if possible on the
Sunday before DASH, with 3-5 people possibly attending. The group also
discussed potential lunar mission opportunities, including the
development of a layered communications and data infrastructure for
moon-based instruments, with APL\'s involvement in delay-tolerant
networking protocols mentioned as a relevant technical foundation.

</details>


# 2026-05-11

* Discuss Jeremy's AWS
* Need to consider connections between schema for FileListing et al. and [relations schema](https://github.com/hapi-server/data-specification-schema/blob/main/relation/base.ttl). We will be defining a type of a dataset. Relations server can be used to query for isAFileListingDataset?  Would need verifier to check that if FileListing declared in /catalog or /info response and relations was capability, that there was consistency.
* action item: run the HAPI spec (the .md file) through AI and have it look for inconsistencies and issues
* action item: could also run our various codes through AI to look for bugs
* action item: check the NOAA NCEI HAPI server to see if it passes our tests
* action item: add the NOAA NCEI HAPI server to our production list
* action item: discuss time change to allow European participation
* Bob: test NCEI server
* Jon: contact NCEI devs
* Develop OpenAPI spec for relations endpoint
* Update relations nightly
* Send Eelco server diff code
* Jon: look at Parquet HAPI server from KNMI for use in HelioCloud: https://gitlab.com/KNMI-OSS/spaceweather/parquet-hapi-server
* note that DuckDB is a fast Python reader for Parquet files: https://duckdb.org/docs/current/data/partitioning/hive_partitioning



# 2025-05-07

Meeting with Jon, Ellco, and Bob;  these are AI notes, but heavily edited by Jon, and so represent a curated and more accurate view of today's meeting. Hand edited action items from the meeting were put live into the notes for next Monday's meeting.

## Quick recap

Discussed the status and implementation / usage plans for HAPI relations -- an ontology and schema for semantic connections between datasets, including plans for a new API endpoint which could be added as early as HAPI version 3.4 since it only adds things (and is hence backward compatible). The conversation covered status and planned updates on server infrastructure and data pipelines.  KNMI space weather data pipelines are now fully in AWS, and there is a new Parquet HAPI server. The NOAA NCEI HAPI server now has many datasets and it worth another look – likely ready for production.  The Parquet format looks very similar to what the HAIP team defined for their caching mechanism (same conceptual file structure for cached files).

## Next steps
* Bob to create an open API schema for the new relations API – Eelco could use this soon as he’s got freedom to develop on his new 2.0 server and Timeline Viewer which is not yet in production
* Bob to test the relations API on client implementations
* Jon to contact NOAA to find out who the contact is for their Timeline Viewer implementation
* Bob to check NCEI's server for compliance 
* Bob to add NCEI's server to production list if it passes the compliance verification
* Jon to poll HAPI team for new, earlier meeting time (Thu & Fri preferred for Eelco)
* Eelco will look at implementing the relations endpoint on his new HAPI server
* Eelco to investigate NCEI's full catalog for potential simplification of his ingest scripts
* Jon to send Eelco information about the cloud catalog and access details
* Bob to see if NCEI folks can add links on their file download page to the HAPI server access
* Bob to look into the DuckDB package for potential use in the HAPI client

## Base Relation Ontology Development

Bob explained the development of a base relation ontology and schema in collaboration with Elsa and Baptiste, defining terms for semantic connections between datasets. Jon clarified that the extensive data structure was designed to enable semantic relationships beyond simple dataset linkages, requiring replication of info response data. Bob demonstrated an example from Intermagnet for a single ground magnetometer station, and how the schema defines relations between datasets and parameters, including parameters and resampling methods, and discussed plans for an API to manage these relations, potentially from hapi-server.org. Eelco acknowledged understanding the concept but noted he had not yet reviewed the details in depth.

## New Endpoint and AI Implementation

Bob proposed adding a new endpoint called "relations" in version 3.4 or 3.5, which would allow data providers like Intermagnet to use either their own or a default implementation if they lack the endpoint. 

## HAPI Spec Feature Implementation

Bob and Eelco discussed implementing the new relations endpoint for the HAPI spec, likely in version 3.4, and since it only adds features, the new version will be backward compatible. Eelco agreed to implement the feature on his new server and use it in the Timeline Viewer client, using JSON-LD and existing relations in Python. Bob suggested creating an OpenAPI schema for the linkages API. Eelco asked if the description of the new API could be gathered either in the HAPI spec or at least contained in a single addendum document. They agreed to come up with an API agreement soon since there is an opportunity to have Eelco test this quickly since his 2.0 server is still in development.

## Server Infrastructure and Data Pipeline Updates

The team discussed updates on server infrastructure and data pipelines. Eelco shared progress on AWS deployment and space weather data pipelines, including the use of orchestration software for automated data processing. They discussed the NCEI portal's API capabilities and the need to encourage more institutions to adopt standardized APIs instead of continuing to use and even create new, bespoke APIs. The group also talked about the use of Parquet files for efficient data storage and retrieval. Eelco is using them already on AWS and explained the benefits of DuckDB for querying these files. DuckDB provides a fast, SQL-like query capability, but you don’t have to pay to maintain a database. All the info for fulfilling the queries is rapidly accessible in the Parquet files.

Action items included contacting NCEI about their API implementation, testing the NCEI server with the verifier, and considering a change in the regular meeting time to accommodate Eelco's schedule.



# 2026-05-04

Agenda
* linkages meeting with Eelco - find some times this week to suggest
* status update from FileListing meeting last week (AI notes posted on File Listing wiki page)
  * https://github.com/hapi-server/data-specification/wiki/file-listings


Topics:
* meeting times suggested for tag-up with Eelco
* SuperMAG status - no updates recently; we could ask SuperMAG PI for some support for HAPI regularization
  * for most recent updates, prob need to wait for Eric's input (request all vars and then subset - this would make verification pass)


# 2026-04-27

<details>
<summary>Lightly edited AI summary for Apr 27, 2026 meeting</summary>

## Quick recap

The team reviewed progress on multiple projects including tracers, file
listings, and server maintenance issues, with discussions around
resource allocation and functionality improvements. They addressed
challenges with the SuperMag project regarding stability and user
registration issues while planning to redirect resources to server
redesign work after implementing current fixes. The team also covered
technical discussions about checksum algorithms, JSON schema validation,
and linkages data, while Jon provided updates on upcoming meetings and
events including a tutorial presentation on event lists.

## Next steps

* Jon to set up a meeting invite for Wednesday 9-11 to discuss file listings
* Jon to reach out to Eellco about testing linkages and managing large connection info
* Jon to meet with Ryan Timmons to co-lead the event list group
* Jeremy to set up a proxy for CDAWeb after fixing the HTTPS/SSH configuration
* Jon to follow up with HAPI dev list about linkages status
* Jon to provide report for upcoming PIHC meeting in May
* Jon to continue developing tutorial materials for the event list group
* Eric to implement fixes for HAPI server this week before heading out
* Jon to touch base with Eric about PSP and HAPI before Eric\'s departure
* Bob to edit the API documentation to remove the parameter requirement for relations
* Jon to provide input for the COSPAR meeting abstract regarding linkages

## Summary

### Project Status and Server Updates

The team discussed the status of various projects, with Jeremy
expressing concerns about ramping up work on tracers and considering
whether to attend a conference in June. Jon mentioned an extended
discussion on file listings and noted that the server was back up,
though Eric had been busy with other projects and had not had time to
address some fixes. Eric indicated that usable functionality should be
available by the end of the week.

### SuperMag Project Resource Challenges

The team discussed the ongoing challenges with the SuperMag project,
where Jon expressed concerns about the high resource usage and limited
remaining funds on the grant. Eric reported that he had made progress by
fixing data validation issues and implementing code to handle duplicate
columns, though Jon noted that the client was still experiencing
stability problems and user registration errors. The team agreed to
consider redirecting resources to server redesign work after the current
fixes are implemented, with Eric confirming he had only charged a few
hours in recent weeks.

### File Listing Requirements Update Discussion

The team discussed ongoing maintenance issues, including a fixed
certificate problem with Hilo Viewer and errors on various landing
pages. They reviewed changes to file listing requirements, which now
include two mandatory fields (time and file URI) with a specific naming
schema, and discussed using double precision for file sizes to overcome
the 2GB limit of integers. The team agreed to create a new branch to
implement these changes, with Jeremy taking the lead on summarizing the
discussion for others to review.

### Checksum Algorithm Implementation Planning

The team discussed implementing checksum algorithms and agreed to create
a new string type that would reference a CSV file containing predefined
checksum algorithm names. They decided to allow both standard algorithm
names (like SHA-1024) and custom X-namespace names, with Jeremy noting
that this would enable comparison of different checksum types even if
the specific algorithm isn\'t understood. The team scheduled a follow-up
meeting for Wednesday 9-11 Eastern to continue working on the
implementation, with Jeremy mentioning that his CDO web server now uses
the file listings feature.

### JSON Schema and Data Systems

The team discussed progress on JSON schema validation in VS Code, with
Bob explaining how to use a subdirectory for instructions and Jeremy
confirming the functionality works for his needs. They reviewed the
status of linkages data, noting that Ilko needs to test the files and
determine if he wants to manage large connection info himself or use a
potential new service. Jon reported on upcoming meetings and events,
including a PIHC meeting in May and a tutorial presentation, while also
discussing the development of a two-tiered schema approach for event
lists that would be applicable across different data systems.

</details>

# 2026-04-20

* Discuss if https://hapi-server.org/search/datasets/#_cols_show=nonempty could be used in GEM demos.
  * some search features still require knowing the right abbreviations; example: Geotail=gtl at AMDA and Geotail=GE and CDAWeb; SPASE does not help fully with this; Bob to discuss with Rebecca as she guides development of a new data center
  * note: AMDA site is copy of SPDF but you cannot tell this from their SPASE record (it looks sourced at AMDA in acknowledgements)
* Jon update on https://github.com/hapi-server/data-specification/issues/282
* Jon update on https://github.com/hapi-server/data-specification/issues/280 - put update describing his IHDEA working group efforts in issue.
* Update on meeting attendance:  GEM (Jon), CEDAR (Jeremy - maybe attend; Jon to send into to Jeremy), COSPAR (Jon)

# 2026-04-13

* Bill Engleke joins us
* Reach out to Katherine?
* Discuss in person meeting.
* GEM July 12-16 in Portland, Maine. Jon will attend.
* Jeremy CEDAR meeting in Des Moines IA June 21-26. Jeremy will participate.
* Bob update on JSON schema for https://github.com/hapi-server/data-specification/issues/282 (done)

# 2026-04-06 
* https://github.com/hapi-server/data-specification/issues/279
* https://github.com/hapi-server/data-specification/issues/283
* https://github.com/hapi-server/data-specification/issues/282
* https://github.com/hapi-server/data-specification/issues/280
* Discuss HAPI posters at https://hamsci.org/; how to link to from our site. TODO: Next in-person meeting, add section to web page on recent activity and projects.
* Jon - EZ Mag units

# 2026-03-30

* Discuss HAPI posters at https://hamsci.org/; how to link to from our site.
* Jon - EZ Mag units
* Jeremy - TestData server updates

# 2026-03-23

* some updates after conversation with Eelco from last Friday; multiple other HAPI servers are appearing!
  * https://hapi.spaceweather.knmi.nl/hapi/info?id=geomagnetic_alerts_noaa
  * https://viewer.spaceweather.knmi.cloud/?layout=layout_icao.json
  * https://www.ncei.noaa.gov/cloud-access/space-weather-portal/api/v1/openapi/
  * https://hapi.swhv.oma.be/SWHV_Timelines/hapi/catalog
  * https://hapi.swhv.oma.be/#server=SWHV_Timelines
  * http://data.spaceweather.acc.knmi.cloud/hapi/about/  or  http://data.spaceweather.acc.knmi.cloud/hapi/catalog/
  * https://gitlab.com/KNMI-OSS/spaceweather/parquet-hapi-server
* Eelco was interested in the schema concept for images too (sub-schemas to describe specific types of image listings in HAPI)
* Jeremy and Jon: current suggested option for file listings: just have two items required; all else options, with some "suggested"

# 2026-03-30

* Discuss https://github.com/hapi-server/data-specification/issues/282
* Remove [AI Meeting Summaries](https://github.com/hapi-server/data-specification/wiki/AI-Telecon-Summaries) at https://github.com/hapi-server/data-specification/wiki given they are now on this page?

# 2026-03-16
<details>
<summary>Lightly edited AI summary for Mar 16, 2026 meeting</summary>
Meeting Summary for HAPI weekly tag-up 2026

Mar 16, 2026 11:58 AM Eastern Time (US and Canada) ID: 161 778 5560

## Quick recap

The team discussed coordinating various demos, including HAPI and Autoplot at the GEM meeting (Portland, July potential HelioCloud demonstrations and serverless webpage presentations. They explored the use of ChatGPT for coding tasks and discussed implementing web servers as proxies, while addressing issues with the SuperMag server and its security rebuilds. The group scheduled several follow-up meetings to discuss file listings, data connections, and ongoing server maintenance, including plans to modify the Happy Data Explorer and address metadata challenges from data providers.

## Next steps

* Jon to send email to Daniel about Helioviewer HAPI server status and CC Jeremy
* Jon to send meeting invite for HAPI Dev meeting on Friday at 10am
* Jon to send meeting invite for Jeremy and Jon's follow-up meeting on Wednesday at 10am
* Jon to check with Rob Barnes or Raphael about SuperMag server status
* Jeremy and Jon to meet Wednesday at 10am to discuss file listing
* Jeremy and Jon to provide update on file listing progress at Friday's meeting
* Sandy and team to update SuperMAG HAPI server to allow pass-through capabilities to work again
* Bob to continue work on HAPI to SPASE metadata and mapping with data providers

## Summary

Demo Planning  For the GEM meeting, Jon noted that while HelioCloud-related demos from the newly started CGS and PSP HelioCloud project were still uncertain, they could potentially include a HAPI client demo, with other tool providers also expressing interest. The group also briefly discussed a proposal for file listings, with Jon and Jeremy planning to meet about it later in the week.  

### Formalizing Data Access Working Group
Jon discussed plans to formalize the data access working group with Jack and Jonathan, aiming to establish a charter and GitHub page. He mentioned his involvement in three idea working groups with potential formal participation. Jon also noted that APL has an internal ChatGPT license, allowing for customized contexts to enhance discussions.

### ChatGPT Enhances Coding Efficiency

Jon shared his experience using ChatGPT to create a script that efficiently counted datasets, highlighting its speed and accuracy compared to previous methods. Jeremy noted improvements in ChatGPT's ability to write working Autoplot scripts over time, suggesting its potential to assist scientists in coding tasks. Bob raised concerns about the need to revisit summer school content due to the ease with which ChatGPT can generate code, and discussed the potential for using ChatGPT to develop a caching tool for Python, with Jeremy noting an existing Java version.

### Web Server Proxy Implementation Discussion

The team discussed implementing a caching web server as a proxy and the potential benefits of rewriting it in Python, with Jeremy noting that unit tests are becoming increasingly important. They explored the use of OpenAPI specifications for RESTful services, with Jon mentioning that Scott ephemeris server successfully integrated with AI to answer natural language questions. The team also addressed issues with the SuperMag server, which is currently down, with Sandy explaining that they are waiting for the SuperMag team to resolve their API issues later in the week.

### Team Scheduling and System Updates

The team discussed upcoming meetings and scheduling. Jon mentioned a Madrigal session on data systems and asked Jeremy about CEDAR in Des Moines. Bob and Jon agreed to decide on COSPAR attendance soon. They also discussed the helioviewer.org HAPI server being down for at least 4 days. The group scheduled a follow-up meeting for Friday at 10 AM Eastern, and Jon and Jeremy planned to meet on Wednesday at 10 AM to discuss file listing matters.

### Data Connections and Server Updates

The team discussed ongoing work on data connections and linkages, with Bob reporting progress but noting some quirks that need addressing. They agreed to modify the HAPI Data Explorer to query and display related datasets, though Bob emphasized the need for clear metadata from data providers. The group also addressed issues with the Helioviewer server, which has been down for several days due to a disk replacement delay, and Jon will reach out to Daniel about the situation. Finally, they scheduled follow-up meetings for Friday at 10 AM and Wednesday at 10 AM to discuss file listing updates and other developments.
</details>







# 2026-03-09

<details>
<summary>Lightly edited AI summary for Mar 9, 2026 meeting</summary>
## Quick recap

The team discussed progress on the SuperMag server and website refresh, with Eric making fixes. It looks like the underlain server will get a complete overhaul to pay down technical debt. They reviewed file listing requirements and data schema specifications, including discussions on mandatory columns, time representation, and unit specifications for file size and other parameters. The team also addressed issues related to handling time strings, checksum algorithms, and unit schemas for datasets, while noting the ongoing server move and its impact on system availability.

## Next Steps

* Eric to complete verification of fixes for SuperMag server this week
* Jon to tag up with Eric next week to scope out remaining work within funding
* Jeremy to implement file listing with required columns using Bernie's web services
* Bob to create issue regarding fill values breaking parsers
* Bob to meet with Elsa tomorrow to iterate more quickly on GitHub issues
* Jeremy to update file listing schema to use "file URI" instead of "file name
* Team to consider adding "long" and "float" data types for 8-byte integers and floating point numbers

## Summary

### SuperMag Server Refresh Discussion

The team discussed progress on the SuperMag server, where Eric reported making progress last week and is currently verifying fixes by testing column-by-column requests. Jon shared that other team members, including Rafael and Rob, are looking at a deeper refresh of the SuperMag website and server due to accumulated technical debt. Bob raised concerns about backward compatibility and potential API changes, suggesting that Eric could help by writing unit tests for the Python and IDL clients to ensure compatibility. Eric confirmed he could assist with writing test code, given his current immersion in the project.

### SuperMag Server Funding Discussion

Jon and Bob discussed the SuperMag server and agreed to tag Eric for funding discussions next week. They also reviewed a schema mechanism for file listings, which Jeremy and Jon had previously discussed. Bob presented some error cases for file size and dimension representations, which Jeremy and Jon confirmed were mostly correct, though they advised against overly complex cases.

### File Listing Schema Requirements

The team discussed file listing requirements and data schema specifications. They agreed on mandatory columns including time, file name, modification time, and file size, with file URI as the string type and units could be specified in VO format - this is still not decided, however. Jeremy noted that the implementation could be simplified by using the LS command, though there were concerns about handling different kilobyte definitions (1000 vs 1024 bytes). The team also discussed the need to link to a standard for unit specifications and considered the possibility of a base class for file listings and event lists, though they decided to focus on other aspects for now.

### Schema Parameter Order and Time

The team discussed file listing and event list schemas, focusing on parameter ordering and time representation. They agreed that required parameters must be in a fixed order, while optional parameters can be in any order. For event lists, they decided to require both start and stop times, with instantaneous events represented by repeating the start time. The team also discussed including JSON schemas or links to documentation for sub-schemas, though they noted this would require further development.

### Checksum Algorithm String Handling

The team discussed issues with handling time strings and checksum algorithms in their data processing system. They agreed to create a new string type in the HAPI spec for checksum algorithms, which would allow them to easily add new algorithms as they become available. Jeremy noted that this mechanism could also be useful for constraining other string types, like file names. The team also discussed the need to be consistent with units, particularly within a file listing, where any extra columns added by a data provider would need to reference a units schema specific to that data, so it is awkward to use a VO-based units schema for the file size units, since that could mean there are two potentially conflicting units schemas for one dataset - this is not tenable.

### Dataset Unit Schema Standardization

The team discussed unit schemas for datasets, focusing on file size and metadata. They suggested that file size should be expressed in VO units (e.g., kilobytes) to avoid conflicts with other unit schemas. However, they recognized that this doesn't fully solve the problem of mixed schemas in the dataset. Bob suggested making file size optional to address this issue, but Jeremy and Jon expressed concerns about removing it. The discussion also touched on the availability of modification date and file size through Bernie's web services.

### Clarifying File Size Units

The team discussed file size units and data types. They clarified that for bytes, both uppercase B (for thousands) and lowercase b (for 1024) are valid, but for network throughput, lowercase b is used. Jeremy suggested introducing 8-byte integers and floats to address file size limitations, and Bobby confirmed that some datasets already use 8-byte integers. The team agreed to prioritize file size over modification date in their implementation, with file size in bytes being the preferred units.

### Schema Handling and Server Downtime

The team discussed schema handling for file listings and event lists, particularly regarding label requirements and unit handling. Bobby reported that the server move was underway but encountered delays, with the system expected to be down until the end of the week, and the team discussed how to handle about page responses during server downtime using cached data.
</details>

* Bob - Discuss https://github.com/hapi-server/data-specification/pull/281
* Continue discussion of [dataset schema](https://github.com/hapi-server/data-specification/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22dataset%20schema%22) issues.

# 2026-03-02

<details>
<summary>Lightly edited AI summary for Mar 2, 2026 meeting</summary>
## Quick recap

The team addressed issues with the SuperMag API and discussed potential solutions for data consistency, with Bob advocating for server-side fixes while Eric raised concerns about API complexity. Bob provided updates on relations code development and metadata documentation efforts, including discussions with World Data Center representatives about improving data availability and review processes. The team concluded with planning discussions around version 3.4 release timing, schema development for various data types, and upcoming meetings including a GEM conference in Portland, while also addressing server configuration challenges and AI-generated meeting summaries.


## Next Steps

* Eric to investigate option of requesting full indices table and filtering/extracting needed columns
* Bob to update documentation regarding discouraged but allowed JSON size=1 case
* Jon and Jeremy to meet Friday 9am to discuss file listing schema
* Bob to fix file listing URL path issue
* Jon to organize meeting with people interested in GEM software/data discussion
* Jon to work on AI meeting summaries
* Bob to meet with Adam Emsley regarding metadata improvements and new datasets
* Jon to coordinate with Baptiste regarding IVOA registry
* Bob to work on ground magnetometer schema and file listing schema
* Bob to coordinate with CCMC regarding linkages effort

## Summary

### SuperMag API Data Mapping Issues

The team discussed issues with the SuperMag API, where Eric discovered that parameter requests to SuperMag sometimes return unexpected and incorrect data due to mapping quirks in the API. Bob advocated for fixing these issues in the HAPI server code, while Eric expressed concerns about the complexity and potential for future API changes. The team agreed to explore a solution where the HAPI server would request the full indices table from SuperMag and then subset and filter the results to ensure consistent and correct data responses.

### Relationship Updates and Testing Plans

Bob discussed updates to the relations code, which now produces relationships for Intermagnet and World Data Center datasets, focusing on inter-relationships between datasets. He mentioned sending example relationship files to Eelco for testing but noted that Eelco had not responded yet. Jon suggested creating a sample file for Eelco's specific site to make it more directly applicable, and Bob agreed to ask Eelco about this in his next response.

### Enhancing Metadata Documentation Practices

Bob discussed ongoing efforts to improve metadata documentation and data availability with Adam Emsley from the World Data Center. They explored creating new datasets, such as timelines of data availability and file listings, to enhance querying capabilities. Bob emphasized the need for a review process to ensure accurate and comprehensive metadata, highlighting the challenges of current documentation practices. Jon acknowledged the difficulty of metadata review due to the specialized nature of the content.

### IVOA Registry and Version Planning

The team discussed several topics, including the IVOA registry task that Jon needs to coordinate with Baptiste, and the implementation of AI-generated meeting summaries. They reviewed issue #269 regarding JSON representation ambiguity, confirming that while size=1 arrays are technically allowed, they are discouraged due to potential confusion with scalars. The team agreed to document these special cases. They also discussed planning for version 3.4, deciding to aim for an end-of-June release to align with summer schedules and pre-semester updates, with Jon suggesting this would allow time for fall adjustments if needed.

### Sub-schemas Development and Standardization

Bob and Jon discussed the development of sub-schemas, with a focus on standardizing variable names and creating JSON templates for ground magnetometer data and file listing schemas. They agreed to collaborate on the file listing schema independently of Bob's efforts, with Jeremy potentially joining to help scope out the revision. Bob noted that the linkages component would require further discussion with CCMC and other stakeholders, as it was a significant and complex effort that might be better handled by others.

### Event List Alignment Discussion

Bob, Jon, and Jeremy discussed aligning the event list and file listing work, focusing on parameter naming conventions and interpretations. Jeremy highlighted the complexity of handling time intervals within files, suggesting a potential new endpoint. Jon and Jeremy agreed to collaborate further, with a meeting scheduled for Friday at 9 AM to work on the event-related tasks. Bob noted that the file listing work was more complex due to additional requirements, such as file listing parameters.

### Data Linking and Schema Challenges

The team discussed the challenges of linking events and file listings, with Jon emphasizing the need for descriptive headers and schemas to clarify data types and purposes. They debated the balance between using schemas to assert data types and relying on semantic labeling, with Jeremy expressing concerns about over-reliance on schemas. Jeremy also confirmed plans to work on the SSC web server, which was postponed from a previous grant, and clarified an issue with file listings that was resolved by ensuring the correct file path was being accessed.

### Server Config and Event Planning

The team discussed server configuration issues, with Bob explaining he uses a Python file listening server rather than Apache, which led to a discussion about server management challenges. Jon announced plans for a meeting at GEM in Portland, Maine, which will be scheduled during student day rather than competing with regular sessions, and confirmed Jeremy's attendance. The team also learned about the Helio Winter School being postponed to January due to funding issues, and Jon mentioned he would work on AI summaries.
</details>

* Eric - SuperMAG update?
* Bob - Update on Eelco's email. Waiting for his response on INTERMAGNET and WDC. Ask him if he wants us to do for his server.
* Bob - Update on WDC emails (Adam)
* Jon - https://github.com/hapi-server/data-specification/issues/280
* Jon - post AI summaries on this page?
* Come up with a priority list for 3.4. Decide on the release data.
  * Ground magnetometer schema
  * File listing schema
  * Other smaller issues
  * Not linkages
* Review file listing issues.

# 2026-02-23

<details>
<summary>Lightly edited AI summary for Feb 23, 2026 meeting</summary>
## Quick recap

The team discussed creating testing schemas and integrating AI summaries into agenda items for better visibility, with plans for a demo at the upcoming COSPAR meeting. They explored formatting requirements and naming conventions for file listings, event lists, and availability information, deciding to use "dataset schema" as a unifying term to describe these related concepts. The group agreed to codify these implementations to ensure consistency across different data sources and planned future discussions on event listings and version updates.

## Next Steps

Bob to create testing schema for ground magnetometer cadences within a week
Jon to try placing AI summaries in the agenda item details section
Team to review availability, file listing, and event list documentation before next meeting
Team to schedule dedicated meeting to discuss event list nuances and requirements
Bob to write up proposal for dataset schema/constraints
Team to create new issue for "dataset schema for HAPI responses" that links to related issues
Bob to send Teams meeting invite to Eric
Team to develop timeline and plan for version 3.4/3.5 features
Team to get feedback from Eelco regarding linkages before finalizing integration into spec

## Summary

### Testing Schema and Demo Planning

Bob and Jon discussed creating a testing schema for Jason LD, focusing on ground magnetometer cadences, which Bob will complete within a week. They also agreed to integrate AI summaries directly into agenda items for better visibility. Jon suggested having a demo of linkages ready for the COSPAR meeting in August, and Bob proposed discussing the file schema for events to stay ahead of future discussions.

### HAPI Protocol Data Schema Discussion

The team discussed defining schemas for file listings and event lists in the HAPI protocol. Jon and Bob explored two approaches: either mandating a specific structure for info responses or providing a mapping to transform existing data into the desired format. They agreed that event lists would likely need to include start and stop times, though there could be flexibility for single-time events. Bobby shared examples of existing event lists, which typically include time ranges and descriptive text. The group concluded that for file listings, they should consider columns like file URL, size, and modification date, while for HAPI responses, they should focus on defining column order and interpretation.

### Data Response Formatting and Planning

The team discussed formatting requirements for data responses and info responses, with Jon explaining that the info response should indicate it describes a HAPI stream file listing with specific constraints. They debated whether to create a new endpoint for events with duplicate time intervals, with Jeremy and Jon agreeing that a dedicated meeting was needed to fully explore this topic. Bob proposed writing up a proposal for event listings and availabilities, while noting that feedback from Eelco was still pending regarding linkages. The team agreed to make planning for version 3.4 or 3.5 a future agenda item, including a timeline for implementation.

### Dataset Schema Standardization Discussion

The team discussed naming conventions for file listings, event lists, and availability information, ultimately deciding to use "dataset schema" as a unifying term to describe these related concepts. They agreed that these schemas would help constrain and standardize responses, particularly for time-range events and file listings. Bob and Jon noted that while these implementations might be similar, they should be codified to ensure consistency across different data sources, including Madrigal and personal space weather stations.
</details>

* Reach out to servers and ask them for citation information. Ask if they will update metadata.
* Eelco's email
* Jon - post AI summaries on this page?
* Updates to https://github.com/hapi-server/servers

<details>
<summary>Hello</summary>
abc
</details>


# 2026-02-16

<details>
<summary>Lightly Edited AI Summary for Feb 16, 2026 Meeting</summary>
## Quick recap

The team discussed technical debt and architecture concerns related to AI coding tools, including their potential impact on the business model and proper JSON format representations for arrays and scalars. They clarified rules around array and scalar specifications while maintaining consistency with existing documentation, and agreed to add clear examples to prevent future confusion. The team also addressed issues with the Verifier code failing on the HAPI server for SuperMag, traced to incorrect variable name mapping, and discussed implementation challenges with the SuperMag API in HAPI regarding parameter name mapping and data retrieval.

## Next Steps

* Eric to fix the SuperMag variable name mapping issue by implementing a better column drop function that doesn't ignore errors
* Eric to test the fix first with indices_base before attempting indices_all
* Eric to verify the SuperMag server's case sensitivity behavior by turning off the ignore flag
* Sandy to post the SuperMag API documentation link in the chat
* Jon to send meeting times to Bob for follow-up discussion
* Bob to commit the clarified spec for single dimension sizes
* Bob to add examples to the spec showing what's allowed and what's not for single dimension sizes
* Eric to create unit tests for the SuperMag server using AI assistance
* Team to formalize the standardization process for Happy as a test case for the new standards working group

## Summary

### AI Development and JSON Standards

The team discussed technical debt and architecture concerns related to AI coding, with Jon expressing concerns about scientists using AI tools like ChatGPT and Codex for development, which could impact their business model. They also debated the correct way to represent arrays and scalars in JSON format, with Bob and Jeremy discussing specific cases and dimensions. The team agreed to make the specification strict but allow for some flexibility in client implementations, with Jon suggesting that clients should accept both formats while the spec should prefer one.

### JSON Size Specification Consistency

The team discussed how to handle size specifications in JSON responses, particularly when dealing with arrays and matrices. They agreed that if no size is specified, it should be interpreted as an array with one element, consistent with existing documentation. Bob noted that most clients are already interpreting size=1 without brackets as an array, and Jeremy expressed concern about potential ambiguity in the specification. The team decided to maintain consistency with existing documentation while considering MATLAB users who may expect matrix behavior, though they agreed to be strict about preventing incorrect interpretations of size specifications.

### Array and Scalar Representation Clarification

The team discussed and clarified rules around array and scalar representations in their specification, particularly focusing on size=1 arrays which were confirmed to be allowed but discouraged. They agreed to deprecate ambiguous cases where arrays are incorrectly labeled as scalars, and decided to add clear examples to the specification to prevent future confusion. Bob mentioned he would commit the clarified specifications, and the team noted that having proper verification tests would help prevent similar ambiguities in the future.

### Verifier Code Case Sensitivity Issues

The team discussed issues with the Verifier code failing on the HAPI server for SuperMag, traced to incorrect variable name mapping between HAPI and SuperMag. Eric explained that the problem stems from case-sensitive variable names in internal tables, which need to be fixed in the existing code. Jon mentioned the formation of a new standards working group, with HAPI potentially serving as a test case for standardization processes. The team agreed to investigate whether SuperMag's column names are case-sensitive and to ensure consistency with SuperMag's documentation.

### SuperMag API Column Mapping Issues

The team discussed issues with the SuperMag API implementation in HAPI, specifically regarding parameter name mapping and data retrieval. Eric explained that most columns associated with indices are affected by a problem where unwanted columns are not being discarded, particularly when requesting non-unit size columns. The team agreed to proceed with fixing the issue by implementing a better column dropping mechanism that doesn't ignore errors, starting with testing on the simpler "indices base" dataset before addressing "indices all". They decided to maintain the current variable naming convention rather than changing it to match SuperMag's inconsistent naming scheme across different interfaces.
</details>





# 2026-01-15

Jon will follow up with Eelco about travel after GEM plans are complete.

# 2026-01-12

<details>
<summary>Lightly Edited AI Summary for Jan 12, 2026 Meeting</summary>
Meeting Summary for HAPI weekly tag-up 2026

Jan 12, 2026 Noon Eastern US Time

## Quick recap
The team discussed provenance and dictionary terms, including various data standards and their potential implications for consistency across Heliophysics. They identified issues with the SuperMag server API, including incorrect results and lack of documentation, and discussed potential solutions and improvements to the SuperMAG Python client. The team also addressed how to advertise new HAPI servers via the `abouts.json` file (in the servers repo), discussed processes for adding new servers.

## Next steps
* Eric to send another message to Matt about the SuperMag server issue and proceed with creating a patch if no response is received
* Bob to follow up with Eelco regarding the CCM workshop and linkage discussions
* Bob to have student work on converting HAPI data to Pandas DataFrames and adding time variable renaming options to the Python client
* Jon to send calendar invite for Thursday 9am meeting to discuss server list organization
* Jon to set up meeting with Eelco for week of 26th
* Bob to ensure proper citation information is included in HAPI server responses regarding data source origins
* Jeremy to make next Autoplot release use `abouts.json`
* Bob may add an `x_` field to `abouts.json` to account for testing-only servers
* Jon to send meeting description to HAPI cev list regarding Thursday's extended discussion session

## Summary

Provenance and Dictionary Term Analysis

The team discussed provenance and dictionary terms, including DC terms, IVOA, PROV, and data site. They noted some overlap between IVOA terms and identified that [isDerivedFrom](https://www.ivoa.net/rdf/voresource/relationship_type/2016-08-17/relationship_type.html#IsDerivedFrom) was an independent concept not linked to a DataCite entity so it might not be connected to other dictionary systems. Jon planned to send a meeting request to Andriy referencing these terms and their potential implications for consistency across Heliophysics.

SuperMag API Documentation Challenges

The team discussed issues with the SuperMAG server API, where Eric identified that the server returns incorrect results that don't match the request parameters. Bob noted that the API lacks documentation and proper parameter checks, while Jon emphasized the value of the HAPI team's rigorous testing approach. Also discussed: the need for better documentation and potential fixes, with Eric revealing he uploaded the SuperMag API to PiPy last summer. They considered creating a GitHub repository for the SuperMAG Python client, though concerns were raised about repository management and keeping it synchronized with the official source.

SuperMag Server Test Bug Fix

The team discussed a bug in the SuperMag server that causes test failures. Eric and Jon considered patching the client code to work around the issue, but Bob advocated for a hotfix to make the tests pass. They agreed that Eric should implement a patch that makes the happy data more useful, while also adding checks to detect when the server is fixed. Eric will follow up with Matt about a previous message and begin working on the patch.

Enhancing Model Data Accessibility

Bob discussed following up on linkage discussions and the CCM workshop, where they plan to attend and ask questions to encourage the use of more standards. Jon suggested presenting a method for making model data more accessible for comparisons, referencing Darren's previous work at the CCMC. Eric mentioned previous interest in using HAPI for model data comparisons but noted a lack of resources to implement it for the GAMERA model. Bob shared an experience with a student using HAPI to address data discrepancies in a paper, highlighting documentation issues and the importance of anticipating user needs in data accessibility.

HAPI Python Client Enhancements

Bob discussed improvements to the Python client for HAPI, including making it easier to convert client output to data frames and handling time variables. He plans to have a contributor work on these features for the latest version. The group also discussed the need to clearly attribute data sources in citations, particularly for datasets obtained through HAPI. Jeremy raised concerns about contacting data providers for client-related issues, and Bob agreed to clarify this in the documentation. Jon mentioned the upcoming PyHC summer school May 18-22, and Bob plans to incorporate the new client features so they can be part of the PyHC HAPI tutorial.

AI Caching and GitHub Updates

The team discussed Eelco's positive response to AI summary features and his caching implementation, which was demonstrated to be impressive with a visible cache population. They agreed to schedule a follow-up meeting with Eelco, potentially at a different time due to time zone differences, to discuss his caching approach and AI assistance for code reusability. Bob and Jeremy noted that the GitHub server list fetching functionality was nearly complete, with only a few test servers remaining to be organized into a more structured system.

How to Organize Server Listings and Manage New Servers and Test Servers

The team discussed how to handle server listings in `abouts.json` and how to organize the list of different types of servers, leaning towards separate files for production and development servers to avoid confusion (we would not want people expecting performance from dev servers - this ruins the HAPI brand). They agreed that new servers should be added through new server owners submitting a new Issue (rather than a pull request), with production servers requiring vetting before acceptance. The team also discussed adding a "server type" attribute to `abouts.json` entries to clearly indicate whether servers are production-ready or in development.

The team discussed adding a server description tag to each server entry in `abouts.json`, and there was debate on this versus separate files (for prod and dev servers), since there still is value in having all servers in one list.  Test servers (which are production level, but don't really have science data - just content to use when trying / validating a new client) are good to have around. 

They agreed to hold a follow-up meeting on Thursday at 9 AM to further discuss server organization and prepare for an upcoming discussion with Katherine. The team also noted that Eelco would be invited to a separate meeting on the 26th, as APL will be closed on the 19th.
</details>


* SuperMAG update from Eric: the error in the HAPI server was traced back to an inconsistency in the SuperMAG native API itself; also the native API is not documented and does not have error responses for bad input requests (asking for an unknown parameter does not result in an error); error in metadata (local time is not time but is expressed in terms of degrees); bottom line: we need to fix some things upstream; question: does Eric work around, or can we get support on SuperMAG side; there is a a PyPi package, but not really source code for the Python client (this needs to be open-sourced!!); maybe Eric can get deputized to 1) open source the SuperMAG client 2) see if the project can start using that repo for their own code; 3) get a fix in there for the client!
* for now, Eric can add a hot fix on our side;

* Follow-up with Masha on relations/linkages discussions. Ask her about CCMC workshop in June and our participation
  * mostly go to listen and see what modelers need
  * could also present about HAPI as a way to get to lots of data since that facilitates data-model comparisons

* Bob's student experience: easy to use HAPI, but had trouble finding the best source (temp cadence - could only find one hour; could not verify Kp values and student was confused about AE and AL indices - SuperMAG versus traditional); need better ways to help people find stuff!
  * action item:  make more clear about citations so that people don't cite HAPI but rather the ultimate data provider

* Upcoming meetings:
  * Thu, Jan 15, 9am (Eastern US) to 4:30pm extended HAPI work session; hope to include Eelco if we can
  * next Mon (Jan 19) - no HAPI telecon for US federal Holiday
  * Mon, Jan 26 - meet with Eelco if possible (might be too late in day though..)

# 2026-01-05

<details>
<summary>Lightly edited AI summary for Jan 5, 2026 meeting</summary>
Meeting Summary for HAPI weekly tag-up 2026

Jan 05, 2026 11:58 AM Eastern Time (US and Canada)

## Quick recap

The team discussed several technical issues including catalog request failures, server transitions, and metadata management challenges, with specific focus on improving system processes and addressing scaling concerns. Updates were shared on various ongoing projects including server implementations, API access improvements, and provenance tracking approaches, with team members collaborating on different aspects of system development. The conversation ended with discussions about organizational changes including staff retirements and potential new dataset projects, while addressing concerns about resource allocation and project priorities.

## Next steps

* Jeremy to look into CSA server catalog request issue
* Bob to clarify and document the about.json file modification process
* Jon to email Andiry regarding provenance schema discussion
* Jon to schedule a Monday meeting to discuss cadence dataset proposal
* Bob to follow up with Ralph regarding ESA SWE portal API access
* Bob to continue monitoring Catherine's progress on Happy server implementation
* Eric to continue work on generic Python server

## Summary

CSA Server Catalog Request Issue

Bob reported an issue with the CSA server where catalog requests have been failing since May 20th, leading to incorrect order displays. Jeremy, who hasn't looked at the code in two years, acknowledged he would need to investigate how the order is determined. The team discussed that while the catalog appears to be functioning, there may be separate issues with the catalog request and about errors that need to be addressed.  

Server Transition and API Access

The team discussed the transition of a server to a multi-mission platform, addressing scaling issues for survey missions. Bob shared updates on his communication with ESA's SWE portal team, noting a lack of response and plans to follow up. Jon and Bob discussed the need for non-password protected API access and metadata to streamline data interfaces. Bob also provided an update on his collaboration with Katherine, who is developing an experimental server using Sandy's code. They discussed metadata generation challenges and Katherine's progress on an efficient metadata system, with Bob emphasizing the importance of aligning her work with existing solutions. Katherine seems willing to leverage a generic solution that we provide. She's very competent and also super busy, and so seems amenable to the right kind of help.  

HAPI Server and Plugin Progress

The team discussed progress on implementing a HAPI server and plugins, with Bob confirming that Katherine is amenable to using their generated code while writing the plugin. Bob shared that Bill E. had encountered challenges with Python server implementation and suggested exploring framework integration (our code with Django) rather than reimplementation. Eric reported working on SuperMAG issues and mentioned he would identify the root cause soon, while also discussing his debugging approach using breakpoints in the verifier code. Bob asked for Eric to note any potential improvements to the verifier so future people could use it without have to add breakpoints.

Server Information Management Process

The team discussed the process of managing server information in abouts.json files, which is currently maintained manually. Jeremy explained that a few summers ago, he worked with Jon V. and Jon's Student on a server verifier for liveness testing. Bob noted that when adding a new server, the abouts.json file should be updated, and this change is reflected in the legacy all_.json file through a nightly process.

Server Metadata Management Process Review

The team discussed the need to clarify and improve the process for managing server metadata, particularly regarding the way some info in the master file i potentially over-written by the automated filing process. Bob explained that the system automatically updates server information nightly, but there was confusion about which parts of the metadata should be manually edited and which are automatically generated. Jon suggested creating a separate overlay file for manual edits to avoid conflicts, and Jeremy requested a development version of the system to test with. Bob acknowledged the need for a clearer distinction between volatile and fixed metadata and agreed to leave the discussion open for further clarification.

HDRL Strategy and Server Updates

The team discussed an upcoming HDRL strategy meeting in January where Jon will present on HAPI and HelioCloud projects. They also discussed server configuration conventions, with Jeremy suggesting a focus on reader requirements rather than file formats, and agreed to revisit this discussion when Eric starts working on the new server. The team noted that Baptiste had improved the intermagnet.ttl file creation process by using RDF objects instead of manual string writing.

Data Provenance

The team discussed provenance tracking for data, focusing on how to handle relationships between different versions and sources. They determined they should be careful about using the term "provenance" as some might expect full-featured provenance tracking, and decided to sync up with Andiry about their approach.

Space Data Cadence Project Discussion

The team discussed a potential new dataset project involving cadence information for space data, with Scott proposing to work on it part-time after March. Bobby expressed concerns about maintenance and implementation challenges, while the group debated the project's justification and priority. They agreed to further discuss the proposal at an upcoming HDRL meeting, with Jon suggesting a dedicated Monday HAPI meeting to explore the concept and its potential benefits.
</details>

* CSA server - `catalog/` and `about/` not working
* ESA's SWE has adopted HAPI and it is evidently their main data API; Bob requesting a meeting to ask them about it; it still requires authentication, which makes it hard to integrate with there rest of the HAPI universe, which has no authentication 
* Katherine at Madrigal and their experimental HAPI server; conversation about metadata; they have code for getting metadata, but it is slow (1 day for getting MD from 18 ground magnetometers); she seems OK with using our server that can leverage her plug-in (either a function or command-line program)
* Bob talked to Bill E. at HamSCI - implementing a HAPI server, but JSON format was not quite right; he could also use a generic server; Bob suggests looking how to couple the two frameworks (Django, which Bill is using, plus our generic Python server)
* Eric is a day or so away from fixing the SuperMAG server, then will start on the generic server
* Action items:
  * Jon to contact Andriy for a meeting to line up ontology vocabulary (IVOA items for isDerivedFrom seem isolated from DataCite - what is SPASE doing? See this issue: https://www.ivoa.net/rdf/voresource/relationship_type/2016-08-17/relationship_type.html#IsDerivedFrom )




# 2025-12-15

* Look into having Zoom meeting transcripts and summaries

* Ask Andriy about what SPASE 3.0 will involve in terms of provenance

# 2025-12-08

* talk with I. Jackson from GSU about collaboration opportunities on Heliophysics data and computing infrastructure  (first 30 minutes) 


# 2025-10-01

* any prep for I. Jackson's visit
* set out agenda for Fri / Sat

# 2025-11-17

* Autoplot VAP
* Plan for critical SuperMAG issues
* Discuss India's email

# 2025-11-12

Discussion about future efforts:
* work with Madrigal team to make sure what they do is truly generic
* caching effort - Jeremy will look at Autoplot integration some in the next few months
* need to generate coordinated set of proposals for next year's HAPI efforts; focus on verifier (re-write in Python)

Status:
* CDAWeb server; update sent to tech person, who does the install; latest install of new Java version (at custom URL) is now dead - need gov to re-open...; good swath of virtual variables implemented within the Java (helps with reliability - doesn't depend on other server); some parameters in certain CDFs are derived (computed conditionally from other variables; examples: MMS and THEMIS have conditional variables / filters based on quality indicator) and the Java server now implements many of these
* ESA server - original Cluster HAPI server now has new version, with new API (for how times are represented internally - now all as ISO8601 strings); not deployed yet;  SOAR server is also updated but not deployed - looking like early next year
* Next week: PyHC meeting; Jon to present HAPI on Tuesday at ??
* SuperMAG server - needs some attention; does not verify yet ("desc" instead of "description"); need dedicated person to pick this up very soon
* PDS Server - starting to go through verifier and clear out issues


About Madrigal: they have SuperDARN data (Jeremy got request for it at Iowa), and most SuperDARN data is accessible at the main Madrigal site: https://cedar.openmadrigal.org

Actions:
* Jon to contact Dan Welling and David Hartley about getting some Heliophysics software  / data system tutorials on the GEM schedule (and also think about for CEDAR and SHINE)
* Jon to contact other potential tutorial providers (look over PyHC list of tutorials: SunPy, SWMF, CGS / MAGE, CCMC, 


# 2025-11-03

* Merge for 3.3.1 https://github.com/hapi-server/data-specification/issues/276. Jon needs to update Zenodo. Need new DOI before Bob can create PDF.
* Jon upload DASH talk to [presentations](https://github.com/hapi-server/) repo.

# 2025-10-27

* Follow-up with Bill Engleke
* Invite India Jackson (Helio-Lite and many new projects; asked about where to get started during Jon's presentation)
* Discuss one-week meeting
* Upload presentations

# 2025-10-06
* Discuss https://github.com/hapi-server/data-specification/issues/262

# 2025-09-29
* Continue discussion of https://github.com/hapi-server/data-specification/issues/226

# 2025-09-22

* Work on https://github.com/hapi-server/data-specification/issues/269 (done)
* Work on https://github.com/hapi-server/data-specification/issues/268 (done)
* Discuss https://github.com/hapi-server/data-specification/issues/226

# 2025-09-15

* Missing Zenodo buttons on md files.

Jon's DASH talk:
* announce DCAWeb
* new updates in clients
*success stories: SuperMAG, inter comparison across magnetometers
* Madrigal - a few slides from proposal (HAPI + SPASE)

* Future needs:  common variable names for similar things!
* final goal - semantic integration of data at the science level:  same data structure for all mag data, and particle data, and ephemeris data, and plasma wave data, and plasma parameters, and possibly model output


Bob's IHDEA talk - things encountered during HAPI spec development
* units issue (for CDAWeb server - ISTP does not have units spec, neither does SPASE)
* next layer to be made: is semantic or similar layer on top of HAPI
* benefit is having the applications be developed in parallel with the spec that they are using, such as these:  Autoplot, SPEDAS, Python client, KNMI timeline viewer
* the three "C"s of search:  comprehensive, correctness, clarity



# 2025-09-08

* CDAWeb server - now at and slightly above Nand's server in capability and performance
* SuperMAG - Bob's issues resolved; ready for DASH demo
  * good splash page:
  * https://hapi-server.org/plot/viviz/ab64#catalog=https://supermag.jhuapl.edu/hapi/indices_all&id=SME&mode=thumb
* ideas for involving sustaining HAPI and new people in HAPI development (put into tasks):
  * find more early career people - find tickets of interest
  * Mark N. at SWPC and his group
  * Eelco's group - would they be interested?  (talk to him at DASH? or European Space Weather Week, or US Space Weather Workshop)


# 2025-08-04

Next steps for promulgation:
* Bob looking to create a HAPI-hour on Fridays for previous PyHC students and others to give demos on real-life problems: finding data, comparing sites;
* Jeremy: re-look at search? ability to find data using the conceptual elements HAPI metadata; "Show me all HAPI data related to plasma density from Cassini"; Bob - start with the SPASE-based search to find datasets, and then go from there, and this is clunky; the field is still in the state of needing an expert to guide you in getting started in terms of where to find the best data for a specific problem; consolidated search through all of HAPI `info/`
* Jeremy and Bobby: new HAPI server at CDAWeb is coming soon (few weeks?) via new Tomcat server


# 2025-07-28


# 2025-07-14

*  Ideas for DASH talks: (deadline is August 10?)
  * review step for server metadata
  * DASH / IHDEA:  for HAPI: ideas about standards and collaborations, lessons learned, user-perspective issues (things we wished were better to make standards work better)
  * longer-term potential paper topic: design of community data analysis systems / libraries / collectively developed code bases with a data model so that the plotting is truly separate from the data reading; separate any data reading from other things; community tools to consider: SunPy, SPEDAS, PySPEDAS, PySat, Speasy, SpacePy (has data model!), QDataSet inside Autoplot, MIDL uses Autoplot graphics, in Python: XArray as data model option; our approach would involve schemas on top of a generic read capability
* Specific DASH presentations
  * Jeremy: Autoplot poster; usefulness of data models and APIs for layered, durable, re-usable analysis systems
  * Jon: General State of HAPI - recent features, recent servers; emphasize stds and data models and API too
  * Bob: big picture aspects; lessons learned; user-perspectives about HAPI servers and the spec
  * Bob at IHDEA (coord sys, units)
  * All?   Steps to making HAPI (and Units, and Coord Sys?) an official standard
* AGU Abstracts (July 30) - need to see what sessions there are first

Status items:
* CDAWeb server - meeting Tuesday; need sysadmin support; config. generalizations done and need doc; installation instructions needed (for new sys admins - they are asking for this!); prob. not a virtual host; config describes data storage, etc
* SuperMAG HAPI - no changes; still not validating (units are array; plotting doesn't work - plot tools assume clean schema; fills still need updating to series of 9's; dataset names are OK; description of names needs to clarify HAPI dataset names relative to SuperMAG names; incorrect vector component "A" instead of "Z")
* HAPI Release - still need get PDFs in Zenodo, including 3.3; will just be putting in past PDFs in by hand; we are not linking the GitHub repo at this time; timestamps will not be right since we are uploading them all now, i.e., after the fact); need document describing the process

* Association meeting - next Monday's HAPI meeting will be 2 hours and devoted to adding associations; will have another follow-up later in the week;
  * All: associations google doc: https://docs.google.com/document/d/1MUsriCfQXVHkM9DkCSK8-YeTd9gRhL8nwMiYFfOVhz0/edit?tab=t.0
  * All: Also see related Issue (top level one with links)
  * Use case prep:
  * Bob: related ground mag data from different sites
  * Jon: KNMI examples for cadence 
  * Jeremy: file listings



# 2025-07-07

We need another in-person working session to catch up.

# 2025-06-30

Updates:
* CDAWeb server: Jeremy to move some processing toe GSFC server; metadata stays on his server for now but eventually will also move to GSFC side
* CEDAR report: Interest in HAPI from NCAR people who develop models (see this session for names: https://cedarscience.org/workshop/2025-workshop-waccm-x-tutorial; key contact is Hanli Liu); Calgary people also still interested in(Darren C. and Emma S.)
* SuperMAG status: 5 of 6 changes implemented; move to vector components is next (requires code changes, so more care is needed; much discussion about how 1) dataset names for different baselines (versus datasets with extra cols for diff. coords or baselines) - decision: use 3 simple baseline named datasets; 2) how to get right descriptive info - decision: within the `info` response: a) inside `datasetCitation` should be a link to rules of the road; b) inside the `description` is the paper reference (Gjerloev, 2012)
* PDF of version 3.3 is ready for Zenodo

# 2025-06-09

Discussion on getting HAPI releases into Zenodo
* Jim L. of PySPEDAS has an approach; BUT - can't get DOI into materials that get uploaded!
* see PyHC meeting link: https://drive.google.com/drive/folders/15TokCCAi4XQcYhKxvoYqx7aAhjyrnR_9
* also see YouTube channel for PyHC for his talk:  
* Jeff G at APL has a script that can automate the Gitlab to Zenodo connection

For getting HAPI releases into , we probably only need something simple:
* go back and create past releases based on repo state at proper time for that release
* for each release, follow instructions here: https://github.com/zenodo/zenodo/issues/1463  (this describes a simple call to curl to invoke a web service that makes the connection)

InterMAGNET and WDC:
* both using `vectorComponents` (in the parameter metadata) but neither has the required `coordinateSystemName` to go along with that so it's not clear what frame the vectors are in

SuperMAG:
* Bob described several issues with the server and the data; Sandy to examine those

TODO:
* Jon: reach out to Jeremy for possible info or video on using Autoplot for PDS data on particles and fields
* Jon: submit single slide for CEDAR (one-slide info about HAPI to be shown on continuous slide show during breaks, etc)
* Jon: look at Github to Zenodo links on this Friday

# 2025-06-02

* SuperMAG discussion: https://hapi-server.org/servers-dev/#server=SuperMAG
* Updates to
  * https://hapi-server.org/
  * https://hapi-server.org/servers
  * https://github.com/hapi-server/server-metadata
* Recent meetings with CCMC
* Jeremy and Jon update on Zenodo (see "migrating" note in 2025-05-12 notes for HAPI)
* 
* Need to spend a few hours planning next steps. Several urgent issues: [associations](https://docs.google.com/document/d/1MUsriCfQXVHkM9DkCSK8-YeTd9gRhL8nwMiYFfOVhz0/edit?tab=t.0) for one, due to CCMC discussions.
* x_previousID and recommendations for server upgrade

# 2025-05-19

* Sandy update on SuperMAG
* Chiu, Richard, Sandro follow-up

# 2025-05-12

TODO: Finish uri-time-templates Zendo
* Jeremy made some progress on this

Meeting summary:
* approved PR for clarification of vectorComponents size
* discussed issue #65: https://github.com/hapi-server/data-specification/issues/65
* migrating to more automated Zenodo releases:
   * this is now pretty easy to set up right from GitHub
   * in the repo, create an official release for each version, and then Zenodo can be told about those; if you have the GitHub-Zenodo connection set up, the act of making a new release will push it to Zenodo (presumably as a separate version all under the same DOI)
   * this would be WAY easier than our current approach
   * Question: it is possible to add older, already-released releases from GitHub into Zenodo?
   * Answer: there's a script for it here https://github.com/zenodo/zenodo/issues/1463
   * Some details: we need to create an official release in GitHub for every HAPI version (which we should have done anyway), and then push them one at a time to Zenodo, either as they are created as a previously non-existent release (for ones we don't have yet) or using the above script for existing releases
   * some coordination is needed to get all this done in the right order
   * if you get the order wrong, then some version gets improperly deprecated


# 2025-05-05

Discussion:  several teams looking at HAPI are trying to use it for there entire web back end; need to separate this from HAPI which is retrieval only, and a separate mechanism is needed for search

Based on units working group, we need these attributes:
* unitsSchemaName
* unitsSchemaVersion
* unitsSchemaURL

Right now, we only have `unitsSchema` - see issue https://github.com/hapi-server/data-specification/issues/259
* a similar issue exists for `coordinateSystemSchema`

Action items:
* meet on Wed 3-5pm for HAPI 3.3
* Jon: send email to New Zealand project and ask for a presentation in June
* some references to the effort:
  * https://tilde.geonet.org.nz
  * `curl --header "Accept: text/csv" -o dart.csv https://tilde.geonet.org.nz/v4/data/dart/NZE/water-height/40/15s/nil/2021-03-05/2021-03-05`
* all / Bob: look over slides about Tilde project to understand API



# 2025-04-28


Chiu and Sandro
* CCMC has ISWA server with Dst (from Kyoto) and would like to be able to indicate where it is from
* issue with CCMC is partly about HAPI needed too many dates IDs; also CCMC model dat is episodic, so HAPI needs a good-time-interval mechanism for these kinds of datasets
* we offered to look at their CAMEL API and meet and talk more with Rich and Chiu and Sando

# 2025-04-21

* summary of conversation with Sandro - CCMC standing up HAPI Server for data / model comparison
* SuperMAG update - waiting for authorization steps from sys admin and developer; for now, we will test Sandy's AWS temp install
* prep for discussion with Chiu - understanding what was missing from HAPI: search part?  looks like if they collapse into a more flat set of dataset names, we would be pretty compatible, it looks like
* release of HAPI 3.3 - verifier and schemas are done; ready for PDF to Zenodo

Action items:
* Jon: make PDF of 3.3
* Jon:  transition HAPI 3.0 Zenodo page to multi-version 

# 2025-04-14

CCMC - discussion with Sandro T. about ways to use HAPI for display of parameters in CCMC and especially comparing them to existing data at other sites (Bob has been in discussion with Masa about this and it relates to our linkages issue)
So far, here are the concepts: have tried different names of physical parameters from different databases. Starting place is hapi-server.org; meeting set up for next Mon, 11am Eastern

Discuss https://github.com/uri-templates-time/uri-templates/wiki/Specification (and fact that it has been revised) and https://github.com/spase-group/spase-base-model/issues/39#issuecomment-2790657072

Notes about relationship of URI Templates to HAPi: include the URI template in the info response such as `x_URITemplate` with a link to how to use it?

To make the URI templates a more officially supported and referenced standard:
 * create new repo "specification" in current project and move wiki to a document that is the main document in the specification repo
 * create release of version 1.0 and snap a PDF and put it in Zenodo - GitHub has a way to connect a release to a Zenodo entry (GitHub has instructions on where to click to pass it - tricky part is versions)
 * put each implementation in it's own repo for that specific language

Related to URI Templates:
 * the file naming conventions from SPDF, which are online here: https://spdf.gsfc.nasa.gov/guidelines/filenaming_recommendations.html
 * the full ISTP Standard is now also in GitHub: https://github.com/IHDE-Alliance/ISTP_metadata/tree/draft_AK/v1.0.0/docs

Discussion about templates for CDF content, and viability of JSON schema for the skeleton info / master JSON files.
 * JSON still changing and used internally only so far
 * PyScript now useful for running Python in browser: sSCWeb example: https://sscweb.gsfc.nasa.gov/WebServices/REST/pyscript/


Discuss [unitsSchema issue](https://github.com/hapi-server/data-specification/issues/259)
 * could switch to having very generic name (just `udunits`) for the units spec and then require there to also be a URL in the `info` so that people have to go look it up (right now the URK is in the spec, which is harder to look up); we would require that this URL be to a description of some kind of API doc about how to read the units strings (although we can't really enforce that) since we really only want HAPI to list units specs that have a computer API
 * One specific thing: for the SPASE list of coordinate frames: 
   * could switch to `spase2` instead of `spase2.4.1`
   * then reference this: https://spase-group.org/data/schema/spase-latest.xsd
   * instead of the much more specific https://spase-group.org/data/schema/spase-2.4.1.xsd


# 2025-04-08

* Discuss Masha's email and [linkages table](https://docs.google.com/spreadsheets/d/1-qx5W9dBAOWI72vJfOMZFGNrk2ZxtQCr/edit?gid=591064279#gid=591064279)
* have Masha talk to us next week about how to handle multiple copies of data at different service
* CCMC also has a separate server for model output / prediction data - could this be HAPI? (or could the result of the more complex query be a HAPI server or datasets)
* CCMC thinking about publishing simulation fly-throughs - this could definitely be HAPI!

At APL:
* PSP making a HAPI server for ephemeris data using SPICE

Coordinate system discussion:
* European system (AMDA) has ephemeris access too - again, there is duplication but not exact and little provenance

Getting back to 3.3 release
* highest priority (after discussion with Masha)

# 2025-03-17

* Make plan for finishing linkages; white paper to help guide document decisions. [See our and ChatGPT's proposal](https://docs.google.com/document/d/1fnW8AJVWMfckfc5-59CYHBqaJg6knvTjbjzYzhPCw3E/edit?tab=t.0)

# 2025-03-10

* approve PR on addition of new units schema in list of allowed schemas
  * done - no more PRs
* short discussion on units - where things stand
  * IHDEA Units working group will recommend VOUnits for machine-readable unit strings in Heliophysics
  * if you don't have a units schema already, start using VOUnits; SPASE and ISTP, for example could start using this
* note: the CODATA meeting is this October in Australia - maybe send a HAPI person? (or see if IHDEA can send someone)
* request from Jon: need a list of all the time series data that **NSF** cares about (for the NSF proposal):
  * most of what's in Madrigal, SuperMAG, AMPERE, MANGO, earthquakes (SEEDS file format; see https://ds.iris.edu/ds/ for some , stream flow, atmospheric info(?)


# 2025-03-03

* Discussion about conda-forge package:
  * there is one already! maintained by D. Stansby; it comes from a fully separate repo with it's own copy of the client
  * hapi-client has an issue about this: https://github.com/hapi-server/client-python/issues/68
* S. Poulson doing build for PyHC and hapi-client unit tests were failing; one was for time parser tests; some time strings which used to parse OK are now considered errors
* Discuss Bob's Unit email
  * the IHDEA units working group is now recommending that if you don't have a schema for units, then use VOUnits as the default schema
  * several tickets created... 
* SuperMAG update - status of HAPI server
  * Jon to talk to M. Friel today
* confirm 3.3 ready for release
  * vote on license PR
  * one more ticket
* HAPI server for ephem and pointing data
  * underlying SPICE-specific server (not a HAPI interface)
  * HAPI server wraps underlying server and provides simple table view of pre-canned values (PSP position, planets, other S/C, etc, and also velocities?) and cadences and frames
  * one thing to address is how a science user should know which ephemeris source is the best to use: metadata / provenance problem and the way different communities handle updates to this kind of auxiallary information
* proposal to NSF for HAPI data package ingester / standardizer for Zenodo or similar

# 2025-02-24

* we will meet Tue, 3:30pm Eastern for last ticket for 3.3 release: https://github.com/hapi-server/data-specification/issues/251
* creating a conda package?
  * conda becoming the de-facto way of managing different Python projects with different dependencies - this is a topic of debate
  * conda allows binaries (which we don't need?)
  * pip and conda incompatibility is less now - Bob uses this as his primary mode of packages
  * conda package needs a maintainer (password for conda account, updates for new HAPI versions, unit tests)
  * PyOpenSci has PyPi to conda conversion process that is automated (Bernie uses this, but it has been fragile as the YAML requirements at conda change from underneath you)
  * Sandy: PyOpenSci's advice on going from in-PyPi to Conda forge: https://www.pyopensci.org/python-package-guide/tutorials/publish-conda-forge.html
  * Bernie: this is the same procedure (and grayskull package) that is used for SPDF packages
  * action item (Jon):  research / survey people to find out more about popularity of conda versus pip
* what to present / showcase / teach at combined CEDAR & GEM meetings (June 22-27, 2025, Des Moines, IA)?
  * GEM tutorials day (Bob):  1-2 hours of HAPI in Python notebooks, or similar (like what SPEDAS does routinely); focus is just "taste test" - not enough time for full tutorial
  * also focus on mini-GEM tutorial on day before Fall AGU 2025; ways to combine Gannon storm data from NASA and ESA missions, SuperMAG, etc
* meetings this week to continue the release path for 3.3
* question: what is the KNMI plotting library?  Ans: d3js (which does SVG - slower?); HighCharts; Plotly (NOAA / NESDIS?  spot plotting system)
* for Sandy: send slides on HC access to Bobby

# 2025-02-10

Went over detailed wording in two open pull requests regarding `location` and `vectorComponents`
* https://github.com/hapi-server/data-specification/pull/255
* https://github.com/hapi-server/data-specification/pull/252

# 2025-02-03

* review of HAPI offsite meeting last week
* version 3.3 nearly ready for release: go over last steps
* proposal ideas
* meetings this year


# 2025-01-28

**To Do list for releasing 3.3:**
* make change log - use some AI?
* new schema for 3.3 for verifier
* test server with 3.3 features?
* go through the dev ops process to execute the release:
  * make PDF (Bob)
  * update lots of links
  * release to Zeonodo, including re-vamp of current Zeonodo DOI page, or start with new all-version zenodo
* slides about new release

Other to-do items:
* make 2 slides for Jesper at ISWAT meeting


# 2025-01-27 through 2025-01-29 - In-person meeting agenda

* close issue on adding location (make branch from ticket, add mods using ideas from ticket, make PR, present to HAPI telecon on 1/27, possibly approve PR)


Preparation: Study linkages

* Finish linkages; white paper to help guide document decisions. [See our and ChatGPT's proposal](https://docs.google.com/document/d/1fnW8AJVWMfckfc5-59CYHBqaJg6knvTjbjzYzhPCw3E/edit?tab=t.0)
* Long-term plans and proposals
* servers repo (indexing metadata); need schema for all.json and ways to keep the .txt. and .json in sync
* need schema update for modified `info` response that now includes `altitude` and `location` and `geoLocation`; see issues 232 and mostly 165: https://github.com/hapi-server/data-specification/issues/165
* make official / clean up / finish instructions for adding new server into our official list; requirements: pass validation; stability requirements?  active person behind contact email? acknowledge that we will be displaying status info of your server; future updates when HAPI spec changes; rules / guidelines for when your data changes?; FAIR version of HAPI
* Status page; mechanism for contacting admins.
* Funding for keeping servers running - what mechanism. Discuss ideas with Brian. (IDIQs?)
* add recent presentations to GitHub repo
* look at time range issue by Eelco: https://github.com/hapi-server/data-specification/issues/97

# 2025-01-23

* SuperMAG - server now updated after some down-time and external certificate issues; see https://github.com/hapi-server/tasks/issues/9
* Jon to meet with Jesper 

* Prepare agenda for 
* Jeremy's pull request for https://github.com/hapi-server/data-specification/issues/232
* Jon report on meeting with Jesper
* If SuperMAG not up by end of month, use pass through?
* Discuss [165](https://github.com/hapi-server/data-specification/issues/165)

# 2025-01-13

* Jon to submit to EGU meeting (virtual participation)
* Paper ideas (Announce when SuperMAG magnetometer data available; open standards and documentation to facilitate AI generation of data access ... more of idea for presentation)
* Space Weather Workshop, abstract deadline February 17, 2025, registration deadline of March 5, 2025 https://cpaess.ucar.edu/meetings/space-weather-workshop-2025, March 17-21, 2025 in Boulder, CO
* Meet with Masha about serving simulation data and challenge results via HAPI
* Discuss [165](https://github.com/hapi-server/data-specification/issues/165)

# 2024-11-25

* discuss SuperMAG status
* add recent presentations to GitHub repo

# 2024-11-18

* News:
  * summary of PyHC meeting: new level coming for PyHC projects: bronze, silver gold, each with increasing requirements for things like testing, documentation, interoperability, etc;
  * also was an Open Science Data Systems Workshop; summary: will be some papers on best practices, common terminology, and examples of science dat systems; Earth science has hySDS, an open-source and highly scalable system for managing the largest Earth science missions (75 TB/day plus surge capacity)
* status of FAIR pull request:
  * https://github.com/hapi-server/data-specification/pull/224
  * we had a large discussion on provenance
  * summary: just go with very simple free-text `provenance` attribute at the dataset level for now; need to talk to use-case owners (Baptiste) about anything more details; the linkages endpoint could support provenance info that is based on the time range of the request
  * this is linked to the addition of a files endpoint, which could support fine-grained provenance for file-based data
  * https://github.com/hapi-server/data-specification/issues/218
* Wed. 1pm meeting to close out the FAIR pull request (by adding the agreed-upon `provenance` attribute and cleaning up and finalizing FAIR language
* during AGU, we'd like to have a 6 hour block of time for an in-person HAPI meeting, probably Mon or Wed


# 2024-11-04

* Discuss http://radiojove.net/archive.html
* no meeting next week - because of holiday for some and PyHC meeting
* proposed spec changes to support FAIR principles are ready for some review:
  * `license` keyword will be short-phrase from SPDX.org
  * `provenance` info – need something simple for now; will eventually link to file listings
* upcoming talks:
   * HAPI at PyHC next week: I’d like comments on my slides (unbelievably, a draft is ready now for quick review)
   * HAPI at the Open Science Data System Workshop (Nove 14-15);  ideas welcome
* planning for the future – we need to prioritize our current efforts and have some more intensive meeting episodes
* work on caching is ramping up ahead of AGU
* web page work (by Bob's student): start with current content and revamp CSS; presentation list to be auto-linked to github repo listing presentations

Here’s a list of some things we have going right now that needs to be organized / prioritized:
* central location to find known HAPI servers and datasets
* adding of JSON-LD to central landing page of known HAPI datasets
* centrally track any outages of known HAPI servers
* adding ability to link HAPI datasets together – especially for different cadences
* HAPI caching mechanism
* HAPI amalgamation / local data serving tool
* generic plotting client via adapting of KNMI tool (Eelco Doornbos)
* pursuing standard designation via IHDEA / PyHC
* mapping of HAPI metadata to SPASE
* standard templates for specific kinds of HAPI output
  * file listings
  * event lists
  * data availability info
* pursuing many other data centers for addition of HAPI:
  * U Calgary site with lots of ground-based data
  * Madrigal – the 600 lb gorilla of the CEDAR community (NSF)
  * ESAC is moving to a centralized Heliophysics data system for all its missions that will include HAPI
* integration within HelioCloud – using HAPI for cloud-to-cloud data transfers


# 2024-10-28

Discuss https://docs.google.com/document/d/1j8lMkvwFuJI8pdFK5K42XQL0Ua21aO3UkH8JtZSGqdQ/edit?tab=t.0

Action items:
* Jon and Bob to meet Tue 4pm for finishing FAIR updates to spec
* HAPI Browse Tool needs official name
* Bob to add status into to HAPI Browse Tool page (info for each server)
* DASH outcomes and upcoming PyHC meeting on standards
* Bob: focus on search could be done by making JSON-LD for every HAPI dataset; the focus here is creating rudimentary search mechanism based on the 10,000 HAPI records that now exist; moving to JSON-LD too, so that search engines (Google, etc) can find it; SPASE allows faceted search, which is hard for general Heliophysics - specific communities often have their own search GUIs
* Bob's student has new web site HAPI home page - info density is a little low for people' liking right now; Bob will work with him on this; Bobby is using the "astro" framework for new static page generation

# 2024-10-21

Topics:
* addressing HAPI uptime - Bob has a HAPI server that captures uptime; possibly write client code to leverage this info so other client writers can use it easily (and report server down time as needed)
* Potential other HAPI servers:  Joey at SwRI for TRACERS (would be a C/C++ based implementation)
* SOAR server at ESAC - this will become the main server for Heliophyiscs data at ESAC
* Sandy: HAPI would benefit from more outreach to scientists 

Actions:
* Jon and Sandy meet to talk about outreach to scientists; Eric: replicate a paper - use a specific MMS one that SPEDAS has done before; see webinars for MMS examples for SPEDAS - how how to load and plot data from a specific study; https://www.science.org/doi/10.1126/science.aaf2939  lots of examples are created for or signed off by instrument teams; use data from specific events on Oct 6, 2015; try these: FPI and FGM and plasma beta calculations (that use FPI and FGM) 
* Jon and Bob - prep for next week - finalize the FAIR pull request; go over recent surge-work on linkages


Agenda:
Highlights from IHDEA:
* potential push to add HAPI as an officially recommended standard by IHDEA, which would first require IHDEA to create a standards promotion process, and HAP could be the first project to go through this
* new HAPI servers:  Ralf Kiel has one in Germany for internal; SciQLop (via SpEasy tool by Alexi J.; SpEasy will become HAPI client first, then get used in server to expose data that is not otherwise avail. via HAPI)
* consider supporting Japanese effort by making a pass-through HAPI server over this data:
  * At IHDEA, Emoto Masahiko presented on Data Repository of Aurora Imaging Spectroscopy (DRAIS) and has an Open Data Server with an API for access to their time series data: HySCAI data from Japanese spectral observations; see  https://projects.nifs.ac.jp/aurora/en/repository.html  (can't get this site to respond)

# 2024-10-21
We need to start dealing with the fact that we keep on saying "Search and Discovery is for a different project" but such a project has not emerged. (Prompted by Speasy discussion).

Follow up wiFth Ryan

# 2024-10-07

Agenda:
* Review of the FAIR updates from last week (I updated that branch with my version of Rebecca’s comments)
* A review of some things from the HAPI focus week (which was 2 weeks ago):
  * an idea for linkages using a separate endpoint
  * there is a need to capture a schema (even an informal one) for file listings, event lists, and availability info
* A preview of DASH and IHDEA talks about HAPI


# 2024-09-30

* Allow unitsSchema to apply to only certain parameters? Will know more if need after CDAWeb units discussion.
* Discuss https://iswat-cospar.org/clusters_teams
* 2025 Space Weather Workshop March 17-21, 2025 Boulder, CO - Save The Date! 
* Discuss Julie's/Alex's email about tutorials

Notes from today:
* Some links from the Zoom chat:
  * From Bernie: https://citeas.org/api
  * From Jon: HAPI spec mods for FAIR: https://github.com/hapi-server/data-specification/blob/217-needed-elements-for-fair/hapi-dev/HAPI-data-access-spec-dev.md#86-fair
  * From Rebecca: https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/subject/#subject
  * From Bobby: https://github.com/IHDE-Alliance/ISTP_metadata/tree/main/v1.0.0
  * From Rebecca: example of qualified ref: https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relatedidentifier/#b-relationtype
* Jon's notes about Rebecca'a answers to our FAIR questions (these have also been injected into section 8.6 FAIR on Bob's branch and PR for the relevant issue):
```
Notes about FAIR and HAPI:

on this branch:
https://github.com/hapi-server/data-specification/blob/217-needed-elements-for-fair/hapi-dev/HAPI-data-access-spec-dev.md

add 8.6 FAIR to the TOC


list of known hapi servers could be mentioned in 8.6
CDAWeb references several thousand datasets

more description in point 4 under Accessible
(HAPI is service)
HPDE.io has SPASE metadata registries for Helio data, for example.

Interoperable
mention that the language is JSON
indicate where JSON can be found:
1. info 
2. catalog?include=all 
3. or with the data
links to the document!
and mention that we have a schema

Interoperable:
spell: acessiable

Rebecca: what is definition of 'shared' and 'broadly applicable'?
ans: a lot of people use this!

2. (Meta)data use vocabularies that follow FAIR principles
Rebecca: If we wanted to use vocabularies, what would it look like?

To use FAIR vocab, you need to use something like:
https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/subject/#subject
note: this is mostly for the values of the attributes

subjectScheme:  name of vocab
schemeURI: 
valueIRU:  MMS
classificationCode: 

This is mostly for being able to link keywords about a dataset (not datasets names) so that datasets can be linked more easily.
Since it is focused on discovery, it's not as relevant for HAPI as a service focused on access.

FAIR vocabulary is more about search-related terms

really it's a scope decision - does HAPI really need to use this?
best example of how to use this is how the Subject

HAPI uses some controlled vocab, but not really in for formal way required by DataCite:

(Meta)data include qualified references to other (meta)data

Other metadata can be referenced using additionalMetadata. For units, an external schema can be referenced using unitsSchema. Rebecca: what does "qualified" mean?

Ans:
from DataCite:
qualified ref. means that you choose the relationship type:
this id is related to this other id by a defined relationship
https://datacite-metadata-schema.readthedocs.io/en/4.5/properties/relatedidentifier/#b-relationtype

Provenance bock could could mimic the "related dataset" relationship mechanism by using
lots of prov. is taken care of by
list of relationships allowed can constrain the metadata
just used "derivedFrom" (..other files. for example)
versus including cameFrom (..mission..) which would be harder to implement

for #4:
(Meta)data meet domain-relevant community standards
HAPI is a community standard.

Rebecca: yes, but what other standards are you using, leveraging
Bob:  can we map this to something like OpenAPI mechanisms
Bob: there is not another standard for timeseries in JSON,
Point to specific pieces:  it's a REST PI; it uses JSON with schemas; we use HTTP; we use ISO8601; we follow what community was already using for data server access (hence)

We do these things to support FAIR, and here is where we end (our scope). We are a data access service, and most of the FAIR aspects that we don't cover are covered by the formal pros.
```


# 2024-09-23

working meetings this week:

* Mon 9am to 11am (Jon, Sandy, Jeremy, Bob)
* Tues 9am to noon (Jon, Jeremy, Bob)
* Wed 9am to noon (Jon, Bob, not much Jeremy)
* Thu 9am to 11am - Jon and Jeremy
* Fri 9am to noon? wait and see if needed

Topics for this week:

* settle presentations for DASH and IHDEA
* finish off the section on FAIR and how HAPI metadata is related
* CDAWeb server (Jeremy and Bob)
* SuperMAG server (Sandy and Jon):  https://github.com/hapi-server/tasks/issues/9 and https://github.com/hapi-server/tasks/issues/20
  * KNMI timeline viewer was already doing SuperMAG as a pass-through
* dev ops and releases (Jon): https://github.com/hapi-server/tasks/issues/22  also issue 3 and also 4
  * urgent issues: point releases; patches; Zenodo IDs; larger issue is how to manage releases
* closure on servers.all (Bob and Jeremy): https://github.com/hapi-server/tasks/issues/11
* recommendations / clarification on how to deal with: cadences, file listings, availability in the spec for now (without solving the full, general linkages problem)
* for consideration (but risky as quagmire...):
* linkages between dataset related by cadence; how the linkages are expressed will affect how to communicate that there are other types of things available for a dataset, such as images, file listings, data availability, semantic types of science data, etc: https://github.com/hapi-server/tasks/issues/19


For HAPI meeting at noon:

* can SPDF or HDRL help manage one-off (pass-through) HAPI servers?
  * HDRL might be willing to float specific, small requests for service sustainment (of HAPI servers)
  * justifications would be needed:  how much usage? what are costs, and why is it running?  NASA dataset or personal?  (NASA gets priority) Is it hosted some other way (if it is nowhere else right now, HDRL more interested)?  How often used by community (metrics tbd)?
  * heliophysics.net or helioanalytics.io could possibly host this
  * 100,000 requests in a month with 50GB downloaded is $5/month, and this is a very reasonable level
* (it's better for the archives to pull in services so that they become responsible for them working, especially when breaking changes get made - the other services need to be part of the test process after changes!)




# 2024-09-23

* Rebecca again visits at noon to talk about FAIR w.r.t HAPI

# 2024-09-16

* Jon gives updates on completed tasks
* Bob summarize his meeting with Rebecca and https://github.com/hapi-server/data-specification/pull/224
* Rebecca will join meeting at 12:30 pm to answer questions
* Sandy update on SuperMag and also using Heliocloud for datashop, etc.

Notes: Rebecca joined at 12:30pm; lots of discussion about details of FAIR as it applies to services versus data. There are at least two kinds of identifiers, for example.  A persistent one, like a DOI, and HAPI should not use those as dataset identifiers. This should be provided in the optional `resourceID` field in the `info` response. Some FAIR principles apply to just this identifier (i.e., there should be one).  Other principles related to data identifiers apply across both the persistent id and the local HAPI server id for the dataset.

For provenance, Rebecca suggested just going with something simple: Dataset Version and also HAPI version.

The approach we are taking for a HAPI server to be FAIR:
* make a few changes to the spec to allow for FAIR items not currently present; main ones seem to be: add `dataLicense`, add `provenanceDetails`
* for HAPI to be FAIR, the underlying data must also already be FAIR, and HAPI can't really make up the difference if this is not true
* Bob is nearly done with an Appendix to describe how to express FAIR data using HAPI

Action items:
* Bob works on appendix and we go over it next time with Rebecca starting at noon eastern
* Jon to email Jeremy and Bob about potential longer meetings next week for making further progress on specific issues


# 2024-09-09

* Bob to meet with Rebecca about FAIR request
* merge in Bob's changes for notes and warnings messages.

# 2024-09-02

* Discuss https://github.com/hapi-server/data-specification/pull/223
* From Julie: "Any updates you’d like to present for HAPI at the upcoming PyHC Fall Meeting (looking for it on Day 1 (Nov 11th)? Purely updates, no overview." **Jon will respond to her email.**
* From Rebecca: We discussed a few weeks ago some proposed changes to the HAPI metadata schema. I recall those changes being received well. Do you have any idea what the timeline looks like for a new version of the HAPI metadata schema to be released with those changes? **Bob emailed Rebecca about a meeting this week to clarify some points.**
* Can we get SuperMAG up (We were a month from having it running in 2020 and it would be good to have this finished finally!)

# 2024-08-26

* When new cdaweb server is up, all spase records need to have ProductKey for HAPI server updated. Some will change. 

* Discuss https://ivoa.net/documents/VOUnits/20231215/REC-VOUnits-1.1.html#tth_sEc2.4

* Link in https://hapi-server.github.io/docs/2021_COSPAR.pdf is broken. But text is correct. Problem is with their publication.

* Bob will ask student about creating GitHub runner to generate list of presentations.

# 2024-08-19

How are SPASE records synced with master CDFs? Automated process?

Discuss prep things needed for 3-day meeting.

Mandate upload at least 2 presentations/abstracts to https://github.com/hapi-server/presentations

# 2024-08-12

# 2024-08-05

* Zach to present on verification script that goes through SPASE and tests each mention of HAPI
* name of repo for HAPI tools (since `hapitools` is already taken. **Decided on hapiutils for pypi. Won't change tools-python to utils-python; tools-python may not be a single package and may want "tools-matlab", so don't want to try to have as similar as possible to package name.**
* confirm DASH / IHDEA submissions
* Discuss Simon's email. **No updates. Bob sent clarification about interpretation of 1404 and 1405**

Notes:

* Zach presented on his FAIR analysis script, which also checks HAPI Servers from NASA's SPASE records
  * his code is available in this repo: https://github.com/Kurokio/HDRL-internship-2024
* next working meeting: this Fri 9am - 11am Eastern
* instead of `hapitools` (which is taken) we will use `hapiutils` for the package name (different than repo name)
* Bob suggests having development of HAPI amalgamation tool go through some code review / technique analysis to ensure it is re-using code form previously done solutions to common problems; have Calley reach out when starting a new problem? have discussion first on interface for any new capability (similar to what we did for caching)
  * consider looking at SpacePy since those developers have solutions for similar issues
  * consider a larger group discussion to facilitate ideas for functionality ideas
* DASH/IHDEA talks:
  * DASH: Jon - talk on forward looking view of HAPI; plans and needs to enhance interoperability 
  * DASH: Jeremy: poster / talk about two servers in development: SPDF and ESAC (same new Java server) and NOAA SWPC (own from scratch); also the new ones for Mag data: SuperMAG and WDC
  * DASH: Sandy and Calley: Poster for HAPI Amalgamator basics (need poster representative)
  * DASH: poster by Nobes? or extra slide in Jeremy's talk?
  * IHDEA: Jon HAPI status update (short)
  * IHDEA: Bob covers more general topic about metadata
* Consider Week of Sep 23 as in-person HAPI dev meeting; need venue in remote B&B with good wifi...

# 2024-07-29

* today at 1pm: status of WDC server Adam and Oli; they've been working on this for a month on their own, integrating with existing system

TODO:
 * Jon: email Zach and Rebecca about next week


Agenda items:
* Schedule meeting with WDC devel 1 pm Eastern, July 29 (extend regular  on Mondays, They have a running HAPI server and want feedback.
* talks at AGU (Dec 9-13) and DASH/IHDEA (Oct 14-16; IHDEA Oct 17-18 both in Madrid, Spain - with some remote participation):
  * focus at AGU - networking with people who could use HAPI (NOAA AI center folks, etc); set up several 1 hr meetings
  * Jon: AGU: HAPI overview in one of these:
    * I'd like to present more than the overview / update to also cover applications / analysis and instantiation of HAPI servers
    * **IN039 Big Data and Open Sci. in Helio and Planetary https://agu.confex.com/agu/agu24/prelim.cgi/Session/226235**
    * P042 Machine Learning and Data Science Methods for Planetary Science https://agu.confex.com/agu/agu24/prelim.cgi/Session/226555
    * R2O2R Space Weather Session SH034 https://agu.confex.com/agu/agu24/prelim.cgi/Session/227464
  * Jon: DASH and IHDEA options
    * **forward looking talk:** what could take HAPI to the next level? probs we've encountered; how to enable search, servers going up an down (true for any distributed system with an API approach); people building Visualizations - need more of that!! and this helps you future-proof your app -= your own Viz. tools may age, but if you are accessible via a std, other people's Viz. Apps might work; also looking at making things more FAIR; managing multiple server versions (handle automatically in clients that we distribute); metadata problem - caching of metadata, and fixing / patching of metadata with a possibly centralized overlay of metadata fixes; compelling story of things we can build on from here - what do we focus on next now that reading is becoming more standardized? Tools for data amalgamation are in fledgling state - next step is for more feature-rich set of HAPI-based data manipulations**
    * Getting HAPI up and running on your Data Center (no specific session)
    * Current Reach and Potential of HAPI
    * Automated Testing of HAPI servers
    * Using HAPI Metadata to Populate other Metadata content (would require some work to have something to say)
  * Bob: AGU
  * Bob: DASH - latest capabilities: new data centers / sources and some of the new tools (relatively simple poster)
  * Bob: IHDEA - creation of updated HAPI metadata; has revealed opportunities for improvement in metadata world; relapsed. to SPASE directions; what often gets missed and implications; press is similar to making code - needs evolution and lots of check, esp. overcoming human factors; summary of HAPI experience and recommendations; have Rebecca on this too (for use with her search interface); search only useful if it really has access to everything, and it also needs to not be broken!!, and needs to be more compelling than google! **Also mention about FAIR aspects of HAPI**
  * Nobes / Jeremy: IN-018 Data Deluge (UCAR and HDF) https://agu.confex.com/agu/agu24/prelim.cgi/Session/226709 Caching presentation for DASH; generic capability that can assist clients in any language; also separate presentation at DASH
  * Calley with Sandy? - for DASH only (since deadline is not until Aug 10)?
  * Jeremy: AGU - IN039 Accessing PDS3 an PDS4 in Autoplot, plus some about HAPI
  * Jeremy: DASH
  * ***
  * for later:
  * Sandy / Calley: AGU or DASH or IHDEA: HAPI Amalgamation
  * FYI for AGU - Jon also doing HelioCloud poster in SM033 Dayside Magnetosphere Interactions 


Action items:
* Need to revisit (came up with WDC folks): OpenAPI is catching on and allows auto-generation of clients in any language; but it only deals in JSON, and does pagination for long responses, so an OpenAPI client might be good for interacting with metadata, and we'd still need custom code to deal with our long JSON responses and especially for binary and CSV



# 2024-07-15

Notes:
* web page is updated; looks much better; we could eventually hire professional web developer? (see HDF group page, for one example https://www.hdfgroup.org)

Presentation by Rebecca on FAIR:
* specific citation for the data (not the instrument paper, but a data citation) should be a structured element that includes 4 key  / required fields: Author, Publisher, Year, Dataset Name, optional: Description, Data Version number
* consider adding License for data usage; could be per dataset?
  * suggested on his Creative Commons Zero V1.0
  * spdx.org/licenses
  * https://spdx.org/licenses/
  * For `license` content, she suggests using a link link this: https://spdx.org/licenses/CC0-1.0.html
* Three parts for HAPI team:
  * update schema to reflect ways to capture all FAIR info
  * update verifier to allow for check for FAIR
  * work with existing servers to add updated info for licensing, extra data

Action Items:
* create ticket to update citation element (probably use same element structure for citation in both `about` and dataset `info`)
* add to DevOps page about new releases:  the way to add a new PDF version to Zenodo HAPI entry

# 2024-07-08

Agenda:
* Presentation by Rebecca: FAIR principles
* Sandy: talk about HAPI web page at github.io via astro or jekyll
* To discuss: conferences
  * 2024 Open Source Science Data Repositories Workshop (see email sent to Jon and Bob); sponsored by NASA’s Science Mission Directorate, Caltech in Pasadena, California, Sep 25-27 (Wed to Fri) 
  * DASH (Oct 14-18)
  * AGU (Dec 9-13)

Notes:
* discussion with Zach and Rebecca; main presentation put off to Aug 5 telecon; Zach working in own repo for now; we will consider linking, using or moving to another repo under HAPI later once it's more mature; current location is: https://github.com/Kurokio/HDRL-Internship-2024
* Bob talked to WDC people about their data and API; they have course data going back to 1900; their new API is close but still very programmer-focused; they are open to adding other endpoints and so will likely implement it themselves; Bob gave them the start of a command line program for them to flesh out
* HAPI needs provenance info - see ticket 186; longer discussion needed; including provenance in HAPI info response makes that response time-dependent, which an mess up caching; but not every dataset has files, so listing files might not appropriate for every dataset
* Sandy - we need a repo location for one-off, small tools (Python only); proposal is to create `hapitools` package where people could integrate elements as part of the package or maybe make a sub-package; Jeremy:  call it `tools-python` to follow conventions: Python client is in `client-python` and the import is `import hapiclient` so that the tools import will be 'import hapitools`
* DASH - could we get a 60 to 90 minute tutorial deep dive into HAPI possibly in another room; Sandy will email the committee about demo rooms
* DASH - main HAPI presentation ideas:  process that we go through to get people up and running (social side of it); some of the challenges (provenance, tracking users - should these be in HAPI or SPASE); good place to ask and discuss about cache maintenance / behavior - get other people's perspectives - get feedback on what they have implemented
* IHDEA - community and standards and challenges (provenance, interoperability)



Action items:
* create list of presentations you want to make at DASH and AGU
* Jon to contact SWPC people about HAPI server status
* Sandy and Bob to meet on web site stuff 
* Jeremy, Bob and Bobby to meet on CDAWeb HAPI server
* Nobes and Jeremy to met on caching


# 2024-07-01

* To discuss: 2024 Open Source Science Data Repositories Workshop2024 Open Source Science Data Repositories Workshop (see email sent to Jon and Bob)
* WDC update; 
  * https://wdc.bgs.ac.uk/dataportal/webservice_doc.html
  * they have data to the 1800's; some differences from SuperMAG and INTERMAGNET (these seem to start in 1991, so after the 1989 Quebec storm)
  * Bob will meet with WDC on Wed 9:30 - others can attend; they are revising their API (far along already)
* Rebecca on July 8 - also with intern;
* WDC group on July 15th? Will decide this Wednesday if they want to meet more and pursue HAPI
* where is the global list of ground magnetometer stations and the place(s) to get data from them?
  * JAXA / ARASE in Japan has some ground stations (some with elec. field data)

TODO:
* Jon to email Rebecca to confirm July 8
* Bob to send invite to HAPI developers for WDC meeting
* Sandy to investigate ways to update HAPI web page; better HTML exists - need way to get this through the markdown-heavy approach at github.io using Jekyll (seems complex) or Astro (used by SPDF web developer)

# 2024-06-24

# 2024-06-17

* [SuperMAG metadata notes](https://github.com/hapi-server/tasks/issues/9)
* Rebecca's email about metadata
* [SPASE units](http://mag.gmu.edu/git-data/cdawmeta/data/spase/master2spase-units.txt)

# 2024-05-20
No meeting held.
* Jeremy is working on the new CDAWeb server which is to replace Nand's server
* Jon, Jeremy, Baptiste and Eelko to talk about "relations"
  * multi-resolution
  * other associations to files and other things

# 2024-05-13

Bob - report on Simon's question related to https://github.com/hapi-server/data-specification/issues/105 
# 2024-04-29

Bob - report on INTERMAGNET updates  
Bob - discuss servers should accept blank list of parameters, as in ```parameters=""``` in the request URL (which is like requesting all parameters)


# 2024-04-22

* Discuss https://github.com/hapi-server/data-specification/pulls
* Remaining 3.2 tasks [verifier](https://github.com/hapi-server/verifier-nodejs/issues?q=is%3Aissue+is%3Aopen+label%3A3.2) | [schema](https://github.com/hapi-server/data-specification-schema/issues?q=is%3Aissue+is%3Aopen+label%3A3.2)
* Add https://spdf.gsfc.nasa.gov/pub/catalogs/spdf-plotwalk-catalog.json to template repo?
* Update on https://github.com/hapi-server/data-specification/issues/176

Notes:  
TOPCAT presentation by Mark T.

Questions: Jeremy: all versions? Mark - yes!

Action items:  
 * Keep Mark in the loop on new versions so he can keep TOPCAT up to date!


# 2024-04-01

We are now going to track our TODO items as tickets in a separate repo; here are the ones due for next week:  
[Assignments](https://github.com/hapi-server/hapi-tasks/issues?q=is%3Aissue+is%3Aopen+milestone%3A2024-04-01)

* We all should look through this page and find things that need to be followed up on or that were not finished.

# 2024-03-25
* Discuss Rebecca's email about [ESIP Schema.org Cluster](https://docs.google.com/document/d/1tIlDVnKeocO1E_SSbNaldv0avORfGFdmYDNk_3ub6ik/edit#heading=h.n3stdrckyw1n)
* Discuss how to track to-do assignments

Discussion:
1. talked about SPASE generation tool redo and it could also spit out HAPI metadata; meeting Apr 2 at noon about this
1. put off talking about ESIP time series folks
1. to track to-do items: make new repo for "api-tasks" and everyone look over the last few meeting notes in the wiki and move your items into api-tasks as an issue (assigned to you and with an expected due date, etc)
1. looking over issues for 3.3 and beyond; some are easy; deciding about categorizing all the others
1. nominal target date for 3.3 release is July 1
1. for a next step, look at all issues related to making an "association" or linkage between HAPI datasets; 

# 2024-03-18

1. TOPCAT person Mark can present - maybe at next week's HAPI dev meeting
1. SPASE asks if HAPI has a service description; answer is no, but they can make one if they want to
1. Bob reached out to Das2 HAPI Server person Chris P. who will get it up and running again at UIowa
1. two low hanging fruit servers:  DataShop and SuperMAG
1. discussion of next priorities
1. briefly discussed possibility of a bundle with defined characteristics that allow it to be served from HAPI; needs more development with concepts like the URI template and a HAPI-JSON from CDF mechanism; could be an HTM proposal
1. Bob - magneto-telluric data (as presented at PyHC last week) is something he uses a lot; the EarthScope project via several universities and a larger data effort; Bob would prefer other to pursue this to keep scientific distance; we make a sample data server to get them interested and then there are options: 1) they like it and pick it up themselves; 2) they like it and propose it (as leads) on a proposal with us to help develop it; 3) or we propose it with them as helpers; FYI there is already a Java API for getting to the data
1. go through list of next features for HAPI 3.3 or 4.x (Bob led this)

Action items
1. Jon to release PDF of 3.2 to Zenodo
1. Jon to add Zenodo push to release process
1. **Yes** Bob to check on verifier status - does it handle 3.2 yet? Jeremy will try his 3.2 server with the verifier
1. Jon to work with Sandy to convince Jesper to pull the trigger on HAPI support
1. Jon to see if Nobes can update DataShop server
1. Jon can ask about HelioCloud offering HAPI-ready environment for people with data; or an aspect of HelioCloud could be to provide a HAPI service for data that meets certain ingest criteria
1. Jeremy to poke USGS about stream height dat (lots of these)
1. Jon and Bob to find a way to create a separate TODO list (separate from Issues related to the spec)
1. Jon to delete issue 168 after moving it to new TODO list
1. another issue (157) needs to go on project TODO list
1. **Decided did not make sense. Will discuss** Bob to send email to have people vote on issues for 3.3 - we should pick top 3 or 4 to focus on 
1. decide if we want to do larger releases or small releases

Jon's list of things that HAPI can server that could be described semantically:
1. file list
1. event list
1. availability data
1. different cadence of other dataset
1. geographically co-located list of something (either fixed or moving)

Maybe just have elements within a dataset that identify themselves as being specific types of things.
Ryan M and Rebecca R and Baptiste C have already looked at semantic linkages

# 2024-03-11

1. release of 3.2 ready to go - we can merge the PR if no objections
1. discussion with SWPC developer(s) on HAPI server options
1. location in GitHub for HAPI presentations (SunPy has this)
1. FYI - caching meetings on pause for this week (and next?)
1. list out new features of interest for next release:
* multi-resolution links to different datasets
* federation of HAPI servers or better way to track / report known HAPI servers
* availability info for a dataset
* lists of files (as a provenance mechanism)
* find a way to include provenance in `info` response; address how HAPI communicates provenance for underlying data that is changing; make sure references follow conventions (some now recommend not using URLs but paper titles to go into a search engine)
* possibly a more generic way of semantic communication of HAPI content


Actions:
* check with Bob about Verifier status for version 3.2
* Jon to add repo for talks and presentations
* Sandy and Jeremy to look at Python server (load capacity / multi-threading); also advertise this more!
* eventually have Sandy present about HAPI amalgamation
* also consider Brent or Darren present about using HAPI for model output (spacecraft fly-throughs)


# 2024-03-04

1. release of 3.2 is almost ready; there's a branch for the new 3.2 directory
2. one clarification needs to go in 3.2: Bob created a ticket and will update the text as usual; Jon will get this into the 3.2 release files
3. next week's meeting will start at 1pm to avoid colliding with the PyHC spring meeting (online only; 9am-11am eastern M-Th)
4. next week we will vote on the release of HAPI 3.2
5. Nobes and Jeremy to meet this week on caching items
6. CDAWeb server has trouble with voyager dataset; Bernie looked and it has an empty directory; this Voyager dataset seems to have problems with the current HAPI server (sot it's not a great dataset for testing); best idea is to move to the new Java server that ESAC and NOAA/SWPC are using
7. TOPCAT is now reading HAPI data; Sandy replied to Tess about this and asked to talk about HAPI as a potential VO standard with her sometime
8. Bob will contact the TOPCAT developer to see how HAPI interacts with these services; we talked about TAP servers; actually it is EPN-TAP that is mostly what Heliophysics / planetary sites use in Europe
9. Jon to send around list of upcoming data and software-related meetings to hapi-dev group


# 2024-02-22

1. Review pull requests.
2. Jon integrate change log info into spec document
3. Bob maybe finish TestData3.2 with FITS.

# 2024-02-19

* Discuss Workshop for Collaborative and Open-Source Science Data Systems April 29 – May 1, 2024 at the Laboratory for Atmospheric and Space Physics in Boulder, CO. (Greg Lucas and others)
* Follow-up Meeting is at U of Iowa Aug 12-14 is Open Source SDC and Aug 15-16 is Rebecca's meeting (TWSC funded, if it wins)
* Also in Boulder on May. 29 to May. 31, 2024:  Innovations in Open Science (IOS) Planning Workshop: Community Expectations for a Geoscience Data Commons; https://www2.cisl.ucar.edu/events/innovations-open-science-ios-planning-workshop-community-expectations-geoscience-data
* Discussion about the all.json contents and related federated info that is now being collected in the "servers" Github project; eventually we may want another layer of services on top of this that presents it more as a service and less of a raw set of Github files, but for now we are collecting HAPI server data and can add services later
* Talk about different portals: Heliophysics Data Portal (SPASE driven) at https://heliophysicsdata.gsfc.nasa.gov/websearch/dispatcher which is what Aaron started and runs at SPDF; newer portal is by Rebecca R. and aims to include more solar datasets which are not necessarily in SPASE; [earthdata.nasa.gov](https://www.earthdata.nasa.gov) is for non-experts to find and learn about what is available (theme-based: atm., ocean, etc); leads to hand-selected data products suitable for non-experts and entry into the field; NASA HQ wants other divisions to have a similar thing; key task is metadata creation - will need significant effort to get solar data into SPASE; people are working on this, but it's taking a while and its being done by hand; difficulty with this is that hand-edited metadata becomes obsolete and so not useful). Daniel (at GSFC) works on this under HDRL - progress is slow-ish; nothing public yet; the earth data one looks to have had a lot of financial support over multiple years
* Focus for us for HAPI data - how best to make it searchable in a federated mechanism that knows about all the HAPI resources relevant for a project; might be possible to make SPASE records from HAPI sources (keep it automated so we can adjust to changes in SPASE)
* action item - (Bob) talk to Brian about getting more SPASE from HAPI or other ideas about SPASE evolution

Agenda for Thur 3-5pm (Eastern) meeting on HAPI 3.2 release progress:
1. any comments on the `stringType` wording updates
1. flesh out changeling entries for 3.0, 3.1, 3.2
1. check_array unit tests - are they right and complete?
1. more test cases for 1) schema validation 2) test data servers (esp. for 3.2 and 3.3 test data)
1. discuss what goes in `all.json` and how to arrange

# 2024-02-12

* clarification of tasks at upcoming PyHC events: spring meeting in March online only - Jon to provide HAPI updates; summer school May 20-24 in person - Bob to be there in person for tutorial and roulette/tasking game;
* Mark from NOAA / Colorado U - using the server-java implementation with Eelco's timeline viewer; he's got data going through by creating products by hand, and using server-java as a stand-alone mechanism and providing it data; he does have to make the JSON info for the catalog and info responses
* check up on various other projects - specific meetings scheduled this week (Wed for caching and Fri for 3.2 release push)

# 2024-02-05

Agenda:
* PyHC summer school (May 20-24 in Boulder, CO) needs some HAPI support: "Combining PyHC packages examples"; HAPI adapters seems appropriate, either Kamodo, except there are two version now, someone mad e afford, and that's what you get with pip install kamodo!) or maybe better then is SpacePy or SunPy (bit of a stretch); need someone to help out with this (Jon to find someone - maybe Jon N.)
* COSPAR (in July) presentation by Sandy "HAPI in Analysis Codes" with themes of data amalgamation, TOPS, PyHC, ML, serverless ops; abstract due end of this week
* UCAR / NCAR workshop on data and standards May 29-31
* SWPC is going to make a HAPI Server and use Eelco's tool
* action item run down

Discussion and items that still need action:
* Bob still needs to know what needs to be added to 3.2 (he needs to know the few things that need adding to 3.2), so Jeremy to get short list of things to be added to 3.1 and also 3.2
* updates to check_array.js: major task is to move semantic checking (that can't be done with JSON schema) into a package separate from the verifier; this would give people the ability to fully check the JSON from a server without running the full verifier; the verifier then can use this separate capability inside; Jon to look at the code to see if it has all the semantic checks that are needed
* Jon - Add section to hapi-dev for 3.2 change list (with links to associated issues!)
* Jon - Check that all 3.1 changes actually ended up in the 3.1 change list
* From last week: Jon: remove comment about constraining strings to enums
* From last week: Jon: create pull request for adding error 1412 "unsupported depth value" (comments about this also in the uber ticket above)
* From last week: Jeremy: come up with schema for all.txt

News:
* ESAC server for Solar Orbiter coming along
* SPDF server (having memory issues?) down on weekend due to memory leaks
* for next week: update on the Java server being worked for ESA that will eventually be used at GSFC


# 2024-01-29

Action items for getting 3.2 ready:
* Jeremy: look over 3.1 schema and let Bob know of anything that needs to be added still (do this manually, and put the result sent he ticket); Jeremy has schema-sorting code that may help; Bob's formatting standardizer has made comparisons harder - we need to move to this longer term, but for now, we have just 20 lines of JSON to add into 3.1 (and then 3.2); see this ticket: https://github.com/hapi-server/data-specification-schema/issues/1
* Jeremy: also do this for 3.2 (the current 3.2 is a copy, possibly lightly edited, of 3.1
* Jon and Jeremy: review the test for units and labels (see the same ticket for a description); look at verifier-nodes / lib / checkArray_test.js and make sure the test uses (units string and array sizes) are consistent
* Jon: more reviewing and checking of schema for general errors
* Jon (and see if Nobes wants to help): make lots of examples data-specification-schema / test /3.0 (and other versions) - create examples of info responses that flesh out the core aspects and also some corner cases of the spec; remove scripts that are mixed in with test cases
* Jeremy(?): some clients (TopCat person for example) use our test datasets, so we need to make sure to capture new features of given version of spec so people can have confidence that their client can handle everything even the corner cases
* Bob and Jeremy: Jeremy to ask Chris P to send / show Bob the Python code for plotting time-varying bins, and Bob can see about adding that
* Jon: remove comment about constraining strings to enums
* Bob: move issue about error 1412 from schema repo to specification schema. Done: https://github.com/hapi-server/data-specification/issues/187
* Jon: create pull request for adding error 1412 "unsupported depth value"  (comments about this also in the uber ticket above)
* Someday: now that the catalog can also list all the info MD for each catalog, we need a way to manage the schema objects jointly; to the outside world, there needs to be one schema for each JSON response (one per endpoint) and this will look like there is a lot of copy/paste going on, since the entire info response can be inside parts of the catalog response. So for inside (the JSON schemas that we maintain), there needs to be no copy/paste, and as little code as possible, but somehow (are there JSON #include options?) incorporate certain schemas within others; one option is to have our own way of storing things, and then a set of scripts to create al the endpoint-specific schemas out of our own lean content (but then we have to maintain those scripts)
* Bob and Jeremy: make a JSON schema for the all.txt (shouldn't take long - maybe 30 min) and deprecate the all.txt and encourage people to use the JSON version; there was discussion about having a service to harvest "about/" info and present a cached version of it to people, since if a server goes down, you want' even be able to get to its about page; if a server does not have an about/ response (or its' weak), then we can offer to write an about/ kind of info for any server below 3.2 (and then our cache may or may not have harvested recent info from other servers about/ endpoints)
* Nobes: come up with list of parameters for data caching - options for interrogating the cache and changing settings; Jeremy suggests a no-op implementation that has the right API to the cache to flesh that out; Sandy's three use cases are a good starting point:  don't use the cache (always get live data); only use the cache (don't refresh anything; should a cache miss then be a failure?);  use cache but check every time so that I'm always using the latest data; Nobes will send meeting invite to Jeremy and Bob for brainstorming ideas (mostly the parameters / arguments) on Tue or Wed




# 2024-01-08

Bob and Jon met with Nga Chung at JPL. She leads https://sdap.apache.org/ effort. Will also be working on GRACE follow-on. They've looked into OGC, which has a draft standard. It is complex and not much software written for it. Thinks HAPI is a good candidate. Will report back to us in 3 months.



