# What is the Web's "Service Surface"?

Sedola currently supports:

* [Media Types](https://github.com/dret/sedola/blob/master/MD/mediatypes.md)
* [HTTP Header Field Types](https://github.com/dret/sedola/blob/master/MD/headers.md)
* [Link Relation Types](https://github.com/dret/sedola/blob/master/MD/linkrels.md)

They are currently "extracted" manually from a selected set of Webby specifications:

* [W3C Specifications](https://github.com/dret/sedola/tree/master/W3C)
* [IETF RFC Specifications](https://github.com/dret/sedola/tree/master/IETF/RFC)
* [IETF I-D Drafts](https://github.com/dret/sedola/tree/master/IETF/I-D)

The discussion at WS-REST 2016 identified the following concepts that should be added to the list above:

* HTTP Status Codes
* HTTP Request Methods
* HTTP Content Encodings

This is tracked [as an issue in the Sedola GitHub repository](https://github.com/dret/sedola/issues/13).

Just as an update after the workshop (and already added to the relevant [Sedola GitHub issue](https://github.com/dret/sedola/issues/13)), the following concept now also has been identified as a candidate to be included in a description of the "Web Surface"

* HTTP Cache Directives

Another post-workshop update: since Content Encodings were mentioned, the same reasoning probably applies to Transfer Encodings and these should be added as well? I am assuming that's the case and thus there's another candidate:

* HTTP Transfer Encodings
