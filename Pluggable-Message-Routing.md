## 1. Manual routing using _wire_ nodes

This is the same as creating a new node, and dropping it between wires.  Mostly just a UI nicety, so not sure it's that useful, but here goes...

_Routers_ are a special type of node that are associated with wires. They always have one input and one output.

They are not completely hidden in the UI, but do not appear in the palette, and do not appear as nodes on the canvas.  Instead they have a UI on top of a wire such as the name and status.  The routers available could also appear in the info when you click on any wire.  (Currently wire info is not used.)

The default routing is 'none', meaning send directly to connected node.

To change a wire routing:

User double clicks on a wire.
Wire configuration dialog appears.  There we can choose what type of routing to use depending on router nodes installed, e.g. MQTT broker, IPC, TCP/UDP in a pop up.

User chooses 'MQTT router' for example.
The configuration for the MQTT wire routing node appears.
User configures router, configures associated configuration node if needed, leveraging existing node configurations.
User hits OK.

Wire node is added between source and destination node on the wire.  Wire is annotated on the canvas indicating there is a router node associated with the wire, e.g name hovering over the wire as shown.

User hits deploy.

Flow works as usual.  Router node implementation handles communications with outside systems or protocols.

## 2. Dynamic routing using a pluggable _routing_ module

The first idea doesn't handle dynamic routing where the type of routing to choose between nodes in a flow is not configured by the user beforehand.  Another approach is needed to handle the use cases where we want a runtime extension to make decisions on how to route messages:

* distribute flow between cores on a multi-core deployment depending on the number of cores and node types on each end of the wire.
* distribute flow processing between machines in a cluster using a message broker or network protocol in between
* distribute the flow between devices dynamically depending on the mobility of a device, associated connectivity, location, etc..
* (list more)

To do this type of dynamic message routing, we need both runtime changes, and an (optional) way for the user to configure the routing system.

### Runtime changes

An interface to a module that can intercept messages between any two nodes is required.  An implementation can then decide how to forward message.

The default implementation would be the same as it is now, i.e. call node.receive() on downstream nodes (with current cloning and optimizations).

The minimal interface for the module could look something like this:

**`function init(_runtime)`**

Initialise the router.

**`function send(Node source, Object msg): [[String]]`**

Implementation of (current) `node.send()`.  Returns wire lists for nodes that the router couldn't route for the local implementation to handle.

The default implementation supplied would simply do nothing on initialization and return existing wire list on `send()`.

**Open Issues:**
* Improve use cases.
* performance?
* how will this work with extension to APIs needed to provide message delivery guarantees (ref)?
* what if the router wants to handle only a subset of the wires connected to output ports.  Does it return a wire list of the wires it couldn't send to for the local implementation to handle?  Would return an array of an array of strings, revised wire lists.  Empty if all handled...

### User interface

A router implementation could supply a user interface to configure itself using a node implementation in the same package.  This node could extend the node-red user interface by adding (for example) an additional 'Router' side panel as the Dashboard and Debug nodes do.  If needed, this panel could be used to communicate with an endpoint added by the router node for configuration.

### Router configuration storage.

A router can use any way it wants to store its configuration, but the router module will have access to the runtime in case it wants to store and retrieve configuration in the flow.

There could be a single router installed at any one time.  A composite router could be developed to chain routers if desired

### Module runtime configuration

To configure node-red to use a router, the router module would be set in the settings, in a similar way to a storage module.

