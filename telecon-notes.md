# 2017-06-06

Discussion 1: clarity needed for multi-dimensional data when one or more dimensions does not have any 'bins' associated with it; right now, the spec pretty much says you have to have bins for all dimensions; 

We settled on adding a single line to the spec: If a dimension does not represent binned data, this dimension must still be present in the 'bins' array for each dimension, but that dimension should have '"centers": null' to indicate the lack of binned elements.

Discussion 2: we need a place on the wiki to describe a common set of routines and calling parameters so that all the scripting languages can use the same names for the various types of calls.

Progress on action items from last time:
* Scott added the IDL client to GitHub
* Jeremy started a Java checking client
* most of the people to be contacted have not been yet - we need more to advertise first...

Bob created basic Python and Matlab clients, creating areas for them at the top level of GitHub; these are ready for others to mess around with and add/augment as a kind of joint development.

Jeremy has a Java API checking app (verifier) also at the top level in GitHub, and also open for joint development.





Action Items:
* Bob: email several people to ask about their interest in and potential use of the HAPI spec for their data serving interface
* Bob: still working on basic Matlab HAPI client
* Bob: email SpacePy people about HAPI client development and status of SpacePy
* Jeremy: work on rudimentary server checking mechanism
* Jon: add code to the verifier and see how it could be migrated to be or at least use a generic Java client
* Bernie, Bobby, Nand - CDAWeb server is progressing but not done
* Jon, Todd - start a collaborative effort to create a Python client in association with the SpacePy people
* Jon: waiting to hear back from Daniel Heynderickx about newly release version 1.1
* Aaron: update the CCMC people with news about version 1.1





# 2017-05-23

topics discussed:

public versus private data served by HAPI: we won't make usernames and passwords part of the spec, but will have a part of the wiki devoted to implementation guidelines, where we can describe how to best serve data that has both private and public regimes.

Issue: citations - data providers will not like that HAPI obscures the source of the data; data providers won't get credit for serving their data, the won't know who is using it, and the appropriate reference wont' get cited
Temporary resolution: will add an official issue to capture the need to address this concern; for now, the SPASE record that a HAPI dataset can point to can contain a citation; ultimately, it would be great to have a DOI associated with each HAPI dataset. Also, the resourceURL or the resourceID (or both) can serve as substitutes for a more robust citation.



how many different server implementations are needed? The only viable way for lots of data to stay accessible through HAPI is if the providers who install the HAPI servers also maintain them.  Unused services will fall into disrepair (liek OPeNDAP services at CDAWeb, which got little use.)

Instead of creating an implementation that anyone can use (via a possibly hard-to-design interview process), maybe we focus on getting key providers to have an implementation, and we focus our energy and funding on a team that can help them understand the spec and get a sustainable HAPI installation going.

Multiple groups are working on servers that could be installed by 3rd party users, so this would give users a choice of HAPI server implementations.

We listed organizations that we hope would be interested in providing this kind of common access via a HAPI mechanism:
* CCMC/iSWA
* NOAA - National Weather Service (older:SWPC);  Howard Singer
* NGDC -> NCEI (Spyder, now retired; Rob Redmond potentially interested)
* USGS (Jeff Love)
* Madrigal (MIT/Haystack)
* CDAWeb - Nand Lal working on updating his server to HAPI 1.1
* other SPDF data
* PDS PPI Node (Todd King)
* LASP (Doug Lindholm) LISIRD2 / Lattice Evolution to 3rd party use
* GMU / ViRBO / TSDS
* Univ. of Iowa  - Heliophysics and planetary missions
* APL - Heliophysics and planetary missions
* SuperMAG
* other ground-based magnetometers
* European groups:  VESPA, AMDA (Baptiste Cecconi), other ESA projects (Daniel Heynderickx) 
* software/tool providers:
  * SpacePy - Steve Morely, also John Niehof
  * SPEDAS - Vassilis Angelopoulus (?)


For now, we will focus on working with the set of these groups that are more internal (to the existing HAPI community), such as PDS, CDAWeb, LASP, and CCMC. After we hace some success here, we can branch out to groups like NOAA, USGS, SuperMAG, and the Europeans.

Also, we need client libraries first, before HAPI becomes a compelling option, so several people will start working on those.


Action Items:
* Bob: email several people to ask about their interest in and potential use of the HAPI spec for their data serving interface
* Bob: work on basic Matlab HAPI client
* Bob: email SpacePy people about HAPI client development and status of SpacePy
* Jeremy: work on rudimentary server checking mechanism
* Bernie, Bobby: report back with status from Nand about his updating of the CDAWeb HAPI server to meet the 1.1 spec
* Jon, Todd - start a collaborative effort to create a Python client in association with the SpacePy people
* Jon: email Daniel Heynderickx about newly release version 1.1
* Aaron: update the CCMC people with news about version 1.1
* Scott: commit IDL client to Github area

# 2017-05-16

Agenda:
* final review of changes to HAPI spec document for version 1.1 release
* discussion about implementation activities based on the distributed list of proposed activities

topics discussed:

review of recent edits of spec by Todd, Bob, Jeremy, Jon

new domain hapi-server.org available for examples; Jeremy to make our example links live soon (tonight?)

**Question:** should we allow HAPI servers to have additional endpoints beyond the 4 required ones in the spec?
Todd: no - put them under another root url outside the hapi/ endpoints.  
Bob, Jeremy, Jon : yes, but put in separate namespace under hapi/ext/ or with specified prefix (like underscore)  
**Answer for now:** punt and push this to future version; might be good idea to allow extensions, but we need to figure out how to allow servers to advertise their extensions - it needs to be in the capabilities endpoint. Also, we need to think more about implications. We have a pretty controlled namespace now, so we don't want to dilute that. Silence in the spec for now means people will hopefully realize they are in exploratory territory.

release of new spec!  now at Version 1.1.0; tag is v1.1, name is Version 1.1.0

discussion about https:  we'll need to address this in the spec at some point


re-arrangement of top level documents:  
* move spec to something else besides the README.md
* describe all files in the README.md including the recent versions
* for now, indicate in the README.md where to find the stable release versions


**Action Items**

***

* Todd: create PDF stamp of version 1.1.0 and put in repository
* Jon and others?: update main spec document to indicate that the live version at the tip of the master branch - list of released versions; probably use a different name for the key spec document and put more general explanation in the README.md
* Jon: issues to add:
  * extension to endpoints
  * supporting for https; Let's Encrypt offers free certificates
* Jon: create wiki to keep track of longer running issues, like the activities document or telecon notes
* Jon: close out old issues related to release of version 1.1
* all: consider our set of next key activities: creating personal servers, creating drop-in servers for other people, making lots of data available, creating clients in multiple languages, lists/registries of HAPI servers, integration with SPASE
