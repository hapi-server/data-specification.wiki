This wiki page is for discussion of https://github.com/hapi-server/data-specification/issues/71

2019-08-08

agenda
 
summary of the issues
make sure we all understand the 4 use cases
connect each use case with real-world problems to be solved
decide which use cases to try and implement (if no real-world case connects, then why solve it?)
talk about implementation ideas - staying consistent with existing conventions, as in CDFs, etc.
explanation of $ref in JSON
set up time for virtual hack-a-thon for implementations (this is likely to be a smaller subset of people)


discussion points:

5th use case:  ability to handle changing number of bins; spec really only handles fixed number of bins; need impl. note to explain how to work around this using FILL for bin ranges to indicate absence of bin (given that the max number of bins was specified initially)

about option 3: a value in the data stream is replaced by a constant value in the header.

This is an optimization that allows bin ranges that don't change very often to be indicated as a non-varying, time varying parameter; it has lots of implications (for caching, etc) and the re-sending of the same bin ranges might not be too bad (because of automated server-side compression), so perhaps we can deal with this one later, after talking with Jeremy on implications

consider a setting that could be sent to the server to indicate wether the server should do all de-referencing; default would be to do all de-refs on server, and clients could indicate if they want a more sophisticated server could indicate in the capabilities if could take a request to leave references as is (with no dereferencing)

use case 4 - this would allow linking uncertainties to their value parameters; not likely to collide with solution of 1-3, so also deal with this one later; other possible linkage - quality flags; linking these together would be beneficial so that when subsetting, the support variables would get subsetted in the same way

use cases 1 and 2 are the focus; 3 is questionable; 4 is defered

implementation ideas:
use case 1: $ref mechanism in JSON is sufficient, possibly with some arrangement constraints to keep un-dereferenced JSON headers clean and/or uniform; emphasize that is is just for header substitution, not assembly of complex structures / objects with linkages, etc.

use case 2: might need special syntax to capture how to associate parameter values with time-varying bin values, but we should stay close to or reuse existing $ref syntax as much as possible - don't re-invent unnecessarily!

The most pressing issue is case 2, and this is not solvable with $ref techniques alone. There are implications for the client data model, that now must manage time-varying bins.

Follow-up:
=========================================================
We will have a follow-up virtual hack-a-thon session on Thursday, August 15, from 11am to 1pm, Eastern.

The focus of the hack-a-thon session will be to discuss implementation options for supporting use cases 1 and 2.
use case 1:  create a way to re-use values in the header via some kind of reference mechanism
use case 2:  allow for the bin centers and/or ranges to be time varying and therefore not be present in the header, but have the header indicate which parameter columns to use for determining the bin ranges and/or centers at each time step
use case 3 was deferred. This involves allowing what Bob called "ghost parameters" that appear in the header as constants, and are assumed to be present on every row, but are not repeated in the stream since they are constant over the time range requested.  This is an optimization, and could be added later.
use case 4 seems separate and is also deferred -- this option would allow uncertainty parameters to be explicitly linked to their value parameters

The reference mechanism for use case 1 should re-use as fully as possible the $ref mechanism already possible for JSON content. Whether the HAPI spec needs to constrain this $ref capability with additional guidelines is something to be determined. Perhaps we require all values to be referenced to appear inside a "constants" block in the header just to keep the reference values from appearing in random places.

Please come to the hack-a-thon with existing, preliminary proposals for what to do -- starting points for our discussion. We will explore the suggested implementations and hopefully come up with something we all can agree on moving forward.

