Notes on suggestions for

* [Durations, cadence, and timeStampLocation](#Durations_Cadence_and_timeStampLocation)
* [Caching](#Caching)
* Serving public and private datasets

# Caching 
HAPI_DATA is the environment variable indicating the HAPI cache directory. If not specified, use the logic of Python's tempfile module to get the system temporary directory (https://stackoverflow.com/questions/847850/cross-platform-way-of-getting-temp-directory-in-python) and append `hapi_data`, for example, `/tmp/hapi_data` will be a common default.

While writing file, append .writing to filename then move filename.writing to filename.

```
hapi_data/
  # http://hapi-server.org/servers/SSCWeb/hapi
  http/
    hapi-server.org/
      servers/
        SSCWeb/
          hapi/
            capabilities.json
            catalog.json
            data/
            info/
              
  # https://cdaweb.gsfc.nasa.gov/hapi
  https/
    cdaweb.gsfc.nasa.gov/
          hapi/
            capabilities.json
            catalog.json
            data/
              A1_K0_MPA/2008/01/
                20080103.csv{.gz}         # All parameters   
                20080103.binary{.gz}      # All parameters       
                20080103.Time.csv{.gz}    # Single column 
                20080103.Time.binary{.gz}   
                20080103.sc_pot.csv{.gz}  # Single column  
                20080103.sc_pot.binary{.gz} 
                ...
              AC_AT_DEF/2009/02/
              ...              
            info/
              A1_K0_MPA.json
              AC_AT_DEF.json
              ...
```
We propose that while this is the typical form which the data take, clients should also check their cache for:
$Y/$m/$d/$H/$Y$M$DT$H$M.Time.csv for "ultra fine" data and $Y/$Y$m.Time.csv for "ultra coarse" data.  The data's cadence parameter, if found, would be used to pick the form of the cache.  Data with a cadence between 1 hour and 1 second should be stored in daily files.

Questions: should metadata (http headers) be cached as well?  should the scientist be able to lock the cache so that updates will not occur?

# Duration

The HAPI specification allows metadata for `cadence` and `timeStampLocation` for a dataset that applies to all parameters in the dataset. The cadence is to be interpreted as the nominal time difference between records.

Consider a parameter composed of measurements in 10 channels with time stamps typically every hour:

```
1999-01-01T01Z,ch1,ch2,ch3,...,ch10
1999-01-01T02Z,ch1,ch2,ch3,...,ch10
1999-01-01T03Z,ch1,ch2,ch3,...,ch10
1999-01-01T05Z,ch1,ch2,ch3,...,ch10
```

Suppose these data are to be represented as a grid of colored tiles with the color indicating the value. There is an ambiguity in how wide the tiles should be in the time direction (in the channel direction, the ambiguity can be resolved by specifying bin ranges). If the cadence of the records returned is uniform or given in the metadata, a typical guess is that the time width of the tiles is the cadence. However, there are circumstances in which this is not correct - for example, the hourly measurements could have been made by an average over +/- 10 minutes. Or, a decrease in the cadence could be a result of the instrument requiring more time to record an accumulation - for example, the "missing" value at hour 04 in the above was not caused by a bad record.

To resolve this ambiguity, we recommend the use of a `x_duration` metadata keyword. Metadata key names prefixed by `x_` are not a part of the standard. If it is found that this is an often used key, it will be added to the HAPI specification. This key can be used at the parameter or dataset level. If it appears at the dataset level, it applies to all parameters. If it appears at the parameter level, it applies to all parameters and the dataset-level value is ignored.

Note that if `duration` is time-varying, the same method for specifying time-varying bins can be used (i.e., the `x_duration` key refers to the name of a parameter that provides the time-varying duration values).

```
{
    ...
    "timeStampLocation": "center",
    "cadence": "PT1H",
    "x_duration": "PT1S",
    "parameters": [
        ...
        {
            "name": "Npart1", // duration is PT1S
            "description": "number of particles measured in channel 1",
            "type": "double"
        }
        {
            "name": "Npart2", // duration is PT10M
            "description": "number of particles measured in channel 2",
            "type": "double",
            "x_duration": "PT10M",
        }
}
```