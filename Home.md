# Demo Notes
## Terms
- _**Stream**_ processes _**elements**_ from a _**source**_ through a _**graph**_ of _**flows**_ into a _**sink**_.
- _**Element**_ some object that is passed in the stream.  It could be a case class, a String, an Integer, etc.
- _**Source**_ where the _elements_ come from. Think of it as an iterator.
- _**Flow**_ a processing step.  This step can convert from one type to another, have side effects, etc.  For example convert an object to json, publish the object to a file/data store/rest endpoint, validate an object, etc.
- _**Graph**_  a set of flows organized into a graph.  Think of it as a diagram on a whiteboard of the processing steps needed.
- _**Sink**_ where the final output goes.  
- _**Back Pressure**_ how to deal with variances in processing speed/volume.

## Examples 
### Stream
1. Take all of the web requests recevied today out of the database where they are stored and generate reports based on ip address, content, etc. and write these reports as html in a S3 bucket to be served up via a web site.
1. Read all of the property updates from a downloaded json file, converting them into an object graph, compare with existing object graphs in a datastore and insert/update those that have changed, while generating a report on how many updates receveid, how many were new, how many were updates and how many were duplicate and store this report in S3,

Note in all of these examples the concept is get an element, do serveral steps (which could be simple transformation or have side effects) and then do something with the final result. And do this repeatedly for each element.

### Element
1. a ``` case class Comment``` that represents a comment by an author on a post
1. a trait status result with an implementation that represents a success or a failure
1. an ``` Either[Left, Right]```

### Source
1. reading lines from a file.
1. querying a datastore.
1. requesting data from a rest endpoint.
1. responding to a request on a rest endpoint.

You can use an actor as a source that retreives data (file, database, rest endpoint, etc.) upon request as a source.  The example in the tutorial is the ```scala CommentSourceActor``` that reads ```scala case class Comment``` from a rest endpoint at [JsonPlaceHolder](https://jsonplaceholder.typicode.com/comments), but it could easily be from a database query or an external queue.

_Source_'s typically put elements in an internal queue and the _graph_ pulls from this queue as needed, indicating to the source that an element has been processed so that the source can put another element (if available) in the queue.

### Flow
1. fire a notification to and endpoint (ie. slack, watch tower, log)
1. convert from a json string to a case class instance
1. calculate the factorial of integers
1. write to a data store, file, external queue, etc.

Note that flows can do simple transformations as well as have side effects.  Each flow gets an input element of some type, does one thing (ie. one step) on that element and then outputs an element (which could be the same as the input or a different type).

### Graph
1. ``` text
                                 /- write summary to datastore -\
    source -> convert to Json -> |                               |-> increment total --> notify complete -> sink
                                 \- post to web site -----------/
    ```
Note that the graph can do things asynchronously (branch/merge) as well as doing synchronously.

### Sink
1. ignore the final result
1. send a notification
1. indicate that the process is complete
1. write to a data store, file, etc.

Note that sinks can do some processing on the element received, but do not send anything on, they are the terminal point in the stream.

### Back Pressure
1. reading a line from a file on the local file system (ie. the source) is faster than converting to json, posting to a rest endpont, and writing to a database (ie. the graph).
1. reading from a 3rd party endpoint is slower than writing to a local datastore.
1. responding to elements (events) as they arrive, sometimes they come in bunches, other times the are spread out.

Note that streams continue to processes until the source indicates that there are no more elements to process, not just no elements currently available.


