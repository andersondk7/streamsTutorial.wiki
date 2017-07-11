# Design Patterns and Development Steps
This is a _suggestion_ on how to go about designing and implementing a project using Akka Streams.
1. _**Graphs**_, _**Flows**_, and _**Elements**_. -- Write your stream processing graph(s) _on paper(whiteboard)_.  As you do this, define the flows and elements that appear in the graph(s).  Look for common inputs and outputs.  Look for common flows that take the same input and product the same output.  Replace these specific flows with a single flow that takes a function that transforms the input to the output.  I tend to make functions that block always deal with futures.  ```Input => Future[Output]. Do this on paper and be iterative.  It is too early to try and write code.
1. _**Sources**_ and _**Sinks**_.  -- Define the characteristics of the sources.  Are the fixed (known number of elements and then end) or dynamic (process as external events arrive or repeat over same inputs until they reache a terminal state).  Having defined the flows and elements, you will know what the sources must emit and the sinks must receive.  Again do this on paper/whiteboard.
1. Implement the _**Elements**_ and _**Flows**_. -- Now that you know what your stream will process, create the code for the parts.  Unit test the elements and functions that will be in your flows.
1. Implement your _**Graphs**_. --  This will often require you to create _**Fan-out**_ and _**Fan-in**_ junctions and the functions that go along with them.  You can create simple sources and sinks to test your graphs.  Consider simple fixed sized iterators for sources and either write to io or ignore sinks.
1. Implement the _**Sources**_ and _**Sinks**_. -- Create the more involved/complete sources and sinks now that you know the associated graphs will work.

## Tutorial examples
This list maps the steps above to the tutorial [Step13](https://github.com/andersondk7/streamsTutorial#step-13-dynamic-branch).
1. _**Graphs**_, _**Flows**_, and _**Elements**_.  
   - The graph for step 13 is:
    
    ```
                                                                  / -- flowA --\
                                                /-- toProcess -->               | -- flowD --\
                                               /                  \ -- flowB --/              \
                                              /                                                \
                                             /     (non-specials)                               \
      source --> flowReport --> byPostId -->    --------------------------------------------     |--> sink
                                             \     (specials)                                   /
                                              \                                                /
                                               \--------------------- flowC -----------------/
    ```

     where the different flows are replaced with specifics during the spec test.
   - The elements in the tutorial are:
      -  ```adc.tutorial.akka.streams.model.Comment```
      -  ```adc.tutorial.akka.streams.FlowStatus```
   - The flows are defined in ```adc.tutorial.akka.streams.Flows```.  
   - There are specific flows
      -  ```commentReportFlow```
      -  ```statusReportFlow```
      -  ```mergeCompleteFlow```
    - and generic flows that take a function or a file name
       - ```flowWith(f: Comment => FlowStatus)```
       - ```flowWithFuture(f: Comment => Future[FlowStatus])```
       - ```flowToFile(fileName: String)```
       - ```flowFileFuture(fileName: String)```
    ```

1. _**Sources**_ and _**Sinks**_.  
    - The source is defined in ```adc.tutorial.akka.streams.CommentSourceActor```.  It pulls data from the rest endpoint using the actor in ```adc.tutorial.akka.streams.external.web.JsonWebDataSource```.  This actor uses the play ```StandaloneAhcWSClient``` to retreive ```Comments from  [JsonPlaceHolder](https://jsonplaceholder.typicode.com/comments) 
    - The sink is the ```Sink(ignore)``` provided by Akka.

