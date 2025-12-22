# Starting server

If server starts from command line, use, `hapiserver`, `-p`, and `-c`

hapiserver -p PORT -c CONFIG

and ideally

hapiserver --port PORT --config CONFIG

(If not, for example for case where WAR file ..., ignore above.)

# Config file (JSON)

Discuss caching options. Other optimizations. Last modified.

Not a requirement or mandate. But useful if server implementations use. 

If you are looking to not reinvent, could use.

```
{
"about": {}

// Style is not decided upon yet.

"catalog_file": path to JSON file
or
"catalog_inline": {JSON}

// Error if more than one catalog method given

e.g.,
"catalog_command": "node catalog.js" // could be any c/l program that returns {JSON}
"catalog_command": "python catalog.py"
"catalog_command": "cat /tmp/catalog.json"
What to do if something goes to stderr? Ignore.
Any non-zero exit => look for valid json and send
Exit 1 => failure; Exit 0 success. If exit 0, look at stderr.

"info_command": "python info.py --dataset {DATASET}" // If no parameters, server must subset (not part of spec for now)
"info_command": "python info.py --dataset {DATASET} --parameters {PARAMETERS_CSV}"
}

```

