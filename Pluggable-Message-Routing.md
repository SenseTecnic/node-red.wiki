Trello: https://trello.com/c/J7UDbQVP/66-pluggable-message-routing

> The mechanism by which messages are passed from one node to the next should be a pluggable component of the runtime.
> This would enable, for example, a flow that spans multiple runtime instances.
> Other use cases:
> * flow debugger
> * adding custom low-level logging of node send/receive events including the full message data

Thinking about at least two approaches.  The first requires the user to specify the wire implementation on a given wire manually, the next is about providing a runtime component that handles the delivery of some or all messages between nodes.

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

## 2. Routing using a pluggable _routing_ module

The first idea doesn't handle routing where the type of routing to choose between specific nodes in a flow is not configured by the user beforehand.  Another approach is needed to handle the use cases where we want to tap all messages between nodes or need to make decisions on how to route messages between nodes at runtime.

Use cases:

* flow debugger
* low level logging of some or all messages
* flows that span multiple runtime instances:
    * instances running on separate cores
    * runtimes on separate machines in a cluster
    * runtimes in a fog deployment, on devices, gateways, cloud routed dynamically depending on the mobility of a device, associated connectivity, location, etc..

To do this type message routing, we need both runtime changes, and an (optional) way for the user to configure the routing system.

### Runtime changes

An interface to a module that can intercept messages sent by any node is required.  An implementation can then decide what to do with the message, e.g. log, forward to an external system or protocol.

The default implementation would be the same as it is now, i.e. call node.receive() on downstream nodes (with current cloning and optimizations).

The minimal interface for the module could look something like this:

**`function init(_runtime)`**

Initialise the router.

**`function send(Node source, Object msg): [[String]]`**

or

**`function send([[String]] wires, Object msg): [[String]]`**

This method would send messages to connected nodes identified in the source node's wire lists and return lists of node Ids that the router didn't deliver messages to for the local implementation to handle.

The default implementation supplied would simply do nothing on initialization and return existing source wire list on `send()`.

**Open Issues/Questions:**
* performance and optimizations may be more difficult.  Code currently optimizes for no wires, single port & message, and anticipates pre-fetching downstream nodes (I think) which may be more difficult.
* should we first query the router for the revised wire list, then send the message?  This might allow the local implementation to optimize.
* how will this work with extension to APIs needed to provide message delivery guarantees (ref)?  Does the router provide a guarantee that it has sent the message to all wires it has handled?

### User interface

A router implementation could supply a user interface to configure itself using a node implementation in the same package.  This node could extend the node-red user interface by adding (for example) an additional 'Router' side panel as the Dashboard and Debug nodes do.  If needed, this panel could be used to communicate with an endpoint added by the router node for configuration.

### Router configuration storage.

A router can use any way it wants to store its configuration, but the router module will have access to the runtime in case it wants to store and retrieve configuration in the flow.

There could be a single router installed at any one time.  A composite router could be developed to chain routers if desired

### Module runtime configuration

To configure node-red to use a router, the router module would be set in the settings, in a similar way to a storage module.

