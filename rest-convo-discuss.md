## REST Conversation Patterns Discussion

This is a page to post ongoing comments/feedback on the [REST Conversation Patterns](Cesare-Pautasso#conversation) presentation

* Is this meant to be something used as machine-readable? e.g. these diagrams _replace_ code? Or is this mostly as a human-readable documentation for an API? Or as primarily as an analysis tool? [mamund](Mike-Amundsen)

* Really looking forward to a machine-readable representation of this, as discussed maybe as a profile of BPMN? This would be perfect to be linked from documentation/description formats for additional context and description. I am volunteering to help looking into how to start from BPMN XSD (is there even a media type?) and see how to profile this so that the RESTalk profile is well-defined on the schema level. [dret](Erik-Wilde)

* Growth of Microservices means it is getting harder to "see" what is going on in a running system/network of lots of microservices. It would be interesting to know if RESTalk could be leveraged to convert the runtime (realtime) condition of the network into something visible. For example, which components are not healthy, are not being used, are generating errors, etc.