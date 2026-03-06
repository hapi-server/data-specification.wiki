# Base class
* time isotime
* string

# File listing ( extension of Base )
* time - start of time coverage (required)
* filename (required)
* modificationTime (required)
* fileSize (required, note units must be "byte", "kilobyte", "megabyte")
* md5sum/hash
* creationTime (isotime)
* stopTime - stop of time coverage

# Event List ( extension of Base )
* time - of time coverage (required,time)
* stopTime - of time coverage (time)
* filename (required)

Extensions:
* latitude
* longitude
