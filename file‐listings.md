# Base class
* time isotime
* string

# File listing ( extension of Base )
* time - start of time coverage (isotime, required)
* filename (string, required, stringType used for base URI)
* modificationTime (isotime, required)
* fileSize (required, note units must be "byte", "kilobyte", "megabyte", "gigabyte","terabyte", "petabyte")
* md5sum/hash (stringType used to constrain checkSumAlgorithm)
* creationTime (isotime)
* accessTime (isotime)
* stopTime - (isotime) stop of time coverage

# Event List ( extension of Base )
* time - of time coverage (required,time)
* stopTime - of time coverage (time)
* filename (required)

Extensions:
* latitude
* longitude
