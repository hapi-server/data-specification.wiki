Notes on suggestions for

* [Caching](#Caching)
* [Durations, cadence, and timeStampLocation](#Durations)
* Serving public and private datasets

# Caching 

Issues:
* How to handle the situation when the program crashed but `.writing` file was not deleted? Create a file named `filename.writing.pid`, where `pid` is the process id of the writing program?
* Questions: should metadata (http headers) be cached as well?  should the scientist be able to lock the cache so that updates will not occur?

`HAPI_DATA` should be the environment variable indicating the HAPI cache directory. If not specified, the [logic of Python's `tempfile` module](https://stackoverflow.com/questions/847850/cross-platform-way-of-getting-temp-directory-in-python) should be used to get the system temporary directory to which `hapi_data` should be appended, e.g., `/tmp/hapi_data` will be a common default.

While writing a file, a program should append `.writing` to the filename then move `filename.writing` to `filename` when the write is complete.

Subdirectory and file names. We propose that while this is the typical form which the data take, clients should also check their cache for: `$Y/$m/$d/$H/$Y$M$DT$H$M.Time.csv` for "ultra fine" data and `$Y/$Y$m.Time.csv` for "ultra coarse" data.  The data's cadence parameter, if found, would be used to pick the form of the cache.  Data with a cadence between 1 hour and 1 second should be stored in daily files.

If `cadence` is given

* `cadence < PT1S` - files should contain 1 hour of data and be in subdirectory `YYYY/MM/DD/`. File names should be `YYYYMMDDTHH.VARIABLE.EXT`.
* `PT1S <= cadence <= PT1H` - files should contain 1 day of data and be in subdirectory `YYYY/MM/`. File names should be `YYYYMMDD.VARIABLE.EXT`.
* `cadence > PT1H` - files should contain 1 month of data of data and be in subdirectory of `YYYY/`. File names should be `YYYYMM.VARIABLE.EXT`.

Example directory structure for `PT1S <= cadence <= PT1H`:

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

# Durations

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