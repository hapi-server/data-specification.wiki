# Data Server Development in the Context of the Heliophysics Data and Modeling Consortium (HDMC)

started by Jon Vandegriff, Jeremy Faden and Bob Weigel on 2016-12-19 and modified subsequently in discussion during multiple HAPI Data Server Telecons

The following activities describe some of the next steps that the HDMC can take to foster more interoperable data access using the newly developed Heliophysics Application Programmer's Interface (HAPI) specification.

## Activity 0:
any changes to the spec: support modes changes (time dependent DEPEND_1)  
make sure we've not painted ourselves in a corner for higher dimensional data  
support for static datasets? (would require relaxing some basic requirements)
* maybe support this by having a pass-through server that can take static content and
* re-expose it dynamically?
ability to request individual array elements in a data parameter request (like parameters=protons[2])

## Activity 1: Make many datasets available through the HAPI interface

Create full production implementations of HAPI servers at the institutions listed below.  
(Note: it would be best if each team made their code available as open source or at least easily obtainable by other teams so that additional data providers can use it as examples.)

### CDAWeb
- how to do this is ultimately up to Bernie, et al, and these are just suggestions/ideas
- have other teams assist to get it done in less than 3 mos.
- start with just the datasets with master CDFs
- for other datasets (those without master CDFs or other ones that CDAWeb wants to offer), create a framework for capturing the required metadata to hook into their HAPI system

### PDS
- again, this is up to Todd
- maybe focus on a current mission or instrument
- utilize Autoplot readers for PDS datasets?
- only focus on PDS 4 data, depending on expected speed of PDS 3 to 4 migration

### TSDS
- add lots of magnetometer datasets
- how to best deal with datasets that require an account / ID to access
- serve for now as a pass-through server for CDAWeb?
- use the TSDS implementation as a reference implementation (drop-in implementation for use by others?)

### APL
- add multiple instrument datasets
- focus on current missions
- share access with Iowa on JUNO, Cassini

Sample Server
- create a very basic server for client testing
- it just delivers well understood functions (sine wave, simple spectrograms, etc)
- open source code so people can see how to emit HAPI data


## Activity 2: Advertising the HAPI mechanism at multiple venues

EGU meetings?  
MOP meeting in June  
Pick one or two data conferences

Create documentation and workshops for people who want to
1. serve their data using HAPI (by creating their own server or adapting a drop-in server)
2. write a client to access existing HAPI server data
3. use a HAPI client to do analysis

Keep the SPASE crowd up to date on latest versions.

At the beginning, work with specific individuals to bring adoption to key datasets and agencies, like our inclusion of LASP. The SPEDAS developers would also be helpful. Perhaps existing instrument teams, and other data centers.

Also, an EOS article about the Heliophysics Data Environment (HPDE) could describe HAPI and SPASE, and other data infrastructure items.

A separate HAPI paper my be publishable in a methods paper in JGR.


## Activity 3: create multiple clients

Have client developers coordinate so that the native client APIs all look the same.
(I.e., the IDL and the Python calls to get HAPI data look similar – same order for arguments, same time formats, same names for key functions)
Generate the native client APIs first, then have people fill that out.

- create the basic "fill my array" client for multiple languages: IDL, python, Java, Matlab, others (Perl?, C/C++)
- web-app client for simple plotting
- client that is also another HAPI server and offers more advanced data processing capabilities, such as (averaging, spike removal, merging of datasets, etc)
- create a client that can create a local set of files (hourly, daily, monthly, yearly, or custom list of times) from any HAPI server

## Activity 4: create a drop-in server other providers can adapt / use to serve data

Have several types of servers that data providers can choose from to drop in over their data to easily make it available in a HAPI-compliant way.

- a server-side Java web-app that can be dropped into a Tomcat or Glassfish or Jetty, etc. (maybe use Autoplot data reader code inside this to allow easily configurable readers; APL has similar software)

- a script-based solution that does not require a full web-app container, i.e., something you can drop into the cgi-bin directory of a regular Apache web server

The ultimate goal is to have several options for various levels of users, but for non-experts, to have at least one option that guides users through the installation process with an interview-like process that installs the HAPI server and connects existing data to the server.

Key elements to the drop-in server include:
1. a solid reference implementation of the URI Template specification
2. configurable file readers for CDF, ASCII / CSV, binary files (like PDS binaries)

Consider creating a SPASE-driven reader for the cases where the SPASE records are good enough to prime the reader. This will likely require lots of small tweaks to SPASE records if they start getting used this way.

The last stage of the interview process should be to run a test client that tries the newly deployed server and executes basic queries for the catalog and info and data.

Need some testers to try out initial drop-in servers: Darren De Zeeuw (?), CCMC (Justin, Chiu)


## Activity 5: HAPI Registry Development

Options for a registry:
1. none
2. static file with a few people that can add to it:  servers.txt  (add name and description – make is JSON format instead)
3. add a registry endpoint that servers could optionally support; this could be advertised in the capabilities end point (hasRegistry in the capabilities defaults to false if absent); probably to not want to imply relationships (hierarchy) by which server lists others; we do need a naming convention for HAPI servers; this could be hierarchical

Note: probably want to add a naming convention for servers, even now!

Question: where to add the 'name' attribute?
* in the root endpoint (but we said this was non-standard)
* in the capabilities
* in every response?

Also create a mechanism that polls everything in the registry to see which HAPI servers are actually live. Make the live-ness test history available online.


## Activity 6: Security

- need to think through various security scenarios – think about possible exploit pathways for
 	the server
- any differences for https?
- just use http user names and passwords
- develop a test client to probe the security robustness of a new server


## Activity 7: Longer Term Development

- get active SOCs to use this for instrument team support on current and future missions: MMS, Van Allen Probes, JUNO, STEREO
- get instrument teams to use this inside their existing tools (having HAPI client libraries would help with this!)
- seek adoption by major software tools: SPEDAS, AMDA / VESPA
- seek adoption by other communities:
  * ground magnetometers (SuperMAG, other magnetometer chains)
   * Superdarn?
   * Planetary (beyond PPI node of PDS)
   * Geomagnetic index providers (Dst, AE, etc)
   * European, Canadian, and Japanese groups
   * Astrophysics (HEASARC has a lot of time series and event data)
   * USGS

## Activity 8: how to represent HAPI access in SPASE:
1. access URL to hapi root or maybe the info endpoint?
  * AccessURL "http://hapi-server.org/hapi/info?id=DATASET_ID" 
2. name of dataset in HAPI catalog


