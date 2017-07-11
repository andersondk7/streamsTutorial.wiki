# Examples from the tutorial
The tutorials has many steps that build upon each other as new concepts are introduced.  This page selects a few steps that represent a logical example.

## Writing factorials to a file (step3)
The spec test ```IntegerEmitter3Spec``` demonstates a simple _**source**_ of ```Int```, _**flow**_ that generates factorials as the integers pass through the _**stream**_ and a _**sink**_ that prints each factorial as a seperate line in a file.

## Processing reponses from an external rest endpoint (step10)
The spec test ```CommentEmitter10Spec``` demonstrates a _**source**_ of ```Comment``` instances retrieved from an external web service, a _**flow**_ that prints each comment to the console and to a file.

## Processing responses from an external rest endpoint with different flows based on response content (step13)
The spec test ```CommentEmitter13Spec```  demonstrates a _**source**_ of ```Comment``` instances retrieved from an external web service, a _**flow**_ that defaults to printing each comment to the console and to a file but prints to a special file if the ```Comment.postId``` is in a special list.


