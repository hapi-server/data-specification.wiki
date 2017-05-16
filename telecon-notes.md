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
