_**Dependency Format**_

The dependencies is how all the routing occurs for messages streaming inside the ASB. The dependency is a vector in the format

`[["dependencyA","AndDependencyB"],["OrDependencyC","!NotDependencyD"],["dependencyA.error"]]`

The dependency vector shown above indicates that a node will accept a message which is flowing out of a route node named `dependencyA` and also must have been processed by the node `AndDependencyB` successfully.

Alternatively, it will also accept a message flowing out successfully from node `OrDependencyC` as long as the same message was not processed at all by node named `NotDependencyD`.

Finally it will also accept messages which failed process (i.e. had an error) for route named `dependencyA`.