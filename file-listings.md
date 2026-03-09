# String listing class
* time isotime
* string

# File listing ( extension of String listing )
* time - start of time coverage (isotime, required)
* filename (string, required, stringType used for base URI)
* modificationTime (isotime, required)
* fileSize (required, note units must be "byte", "kilobyte", "megabyte", "gigabyte","terabyte", "petabyte")
* md5sum/hash (stringType used to constrain checkSumAlgorithm)
* creationTime (isotime)
* accessTime (isotime)
* stopTime - (isotime) stop of time coverage

# Event List ( extension of String listing )
* time - of time coverage (required,time)
* stopTime - of time coverage (time)
* label (required)

# Extensions to Event List
* latitude
* longitude

# Example proposed output, note x_parameterSchema
```
{
    "HAPI": "3.2",
    "x_createdAt": "2017-02-21T17:27Z",
    "modificationDate": "2026-01-01T00:00Z",
    "x_parameterSchema": "fileList",
    "parameters": [
        {
            "length": 20,
            "name": "Time",
            "type": "isotime",
            "x_format": "$Y-$m-$d_$H:$M:$S",
            "fill": null,
            "units": "UTC"
        },
        {
            "description": "Picture of the creek, unmodified",
            "fill": null,
            "name": "filename",
            "length": 26,
            "type": "string",
            "units": null,
            "stringType": {
                "uri": {
                    "base": "https://cottagesystems.com/data/hapi/pics/",
                    "mediaType": "image/jpeg"
                }
            }
        },
        {
            "description": "File modification time",
            "name": "modificationTime",
            "type": "isotime",
            "fill": null,
            "x_format": "$Y-$m-$d_$H:$MZ",
            "length": 17,
            "units": "UTC"
        },
        {
            "description": "File size in kilobytes",
            "name": "fileSize",
            "fill": null,
            "type": "integer",
            "units": "kilobytes"
        }
    ],
    "sampleStartDate": "2023-01-01T00:00Z",
    "sampleStopDate": "2023-02-01T00:00Z",
    "startDate": "2022-11-01T00:00Z",
    "stopDate": "2026-03-06T00:00Z",
    "cadence": "PT10M",
    "status": {
        "code": 1200,
        "message": "OK"
    }
}

```

See also:
* https://github.com/hapi-server/data-specification/issues/273
