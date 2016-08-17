# External System
Moudle *External System* provides interfaces for interaction with external network systems.

## References
#### Class Diagram
![Protocol - External System](http://samchon.github.io/framework/images/design/ts_class_diagram/protocol_external_system.png)

#### API Documents
  - [*namespace* **external**](http://samchon.github.io/framework/api/ts/modules/samchon.protocol.external.html)
  - [**ExternalSystemArray**](http://samchon.github.io/framework/api/ts/classes/samchon.protocol.external.externalsystemarray.html)
    - *Derived classes*
      - [ExternalClientArray](http://samchon.github.io/framework/api/ts/classes/samchon.protocol.external.externalclientarray.html)
      - [ExternalServerArray](http://samchon.github.io/framework/api/ts/classes/samchon.protocol.external.externalserverarray.html)
      - [ExternalServerClientArray](http://samchon.github.io/framework/api/ts/classes/samchon.protocol.external.externalserverclientarray.html)
    - *Interfaces*
      - [IExternalClientArray](http://samchon.github.io/framework/api/ts/interfaces/samchon.protocol.external.iexternalclientarray.html)
      - [IExternalServerArray](http://samchon.github.io/framework/api/ts/interfaces/samchon.protocol.external.iexternalserverarray.html)
  - [**ExternalSystem**](http://samchon.github.io/framework/api/ts/classes/samchon.protocol.external.externalsystem.html)
    - [IExternalServer](http://samchon.github.io/framework/api/ts/interfaces/samchon.protocol.external.iexternalserver.htm)
    - [ExternalServer](http://samchon.github.io/framework/api/ts/classes/samchon.protocol.external.externalserver.html)
  - [**ExternalSystemRole**](http://samchon.github.io/framework/api/ts/classes/samchon.protocol.external.externalsystemrole.html)

#### Source Codes
  - [**ExternalSystemArray.ts**](https://github.com/samchon/framework/blob/master/ts/src/samchon/protocol/external/ExternalSystemArray.ts)
    - [ExternalClientArray.ts](https://github.com/samchon/framework/blob/master/ts/src/samchon/protocol/external/ExternalClientArray.ts)
    - [ExternalServerArray.ts](https://github.com/samchon/framework/blob/master/ts/src/samchon/protocol/external/ExternalServerArray.ts)
    - [ExternalServerClientArray.ts](https://github.com/samchon/framework/blob/master/ts/src/samchon/protocol/external/ExternalServerClientArray.ts)
  - [**ExternalSystem.ts**](https://github.com/samchon/framework/blob/master/ts/src/samchon/protocol/external/ExternalSystem.ts)
    - [ExternalServer.ts](https://github.com/samchon/framework/blob/master/ts/src/samchon/protocol/external/ExternalServer.ts)
  - [**ExternalSystemRole.ts**](https://github.com/samchon/framework/blob/master/ts/src/samchon/protocol/external/ExternalSystemRole.ts)

## Basic Classes
#### ExternalSystemArray
An array and manager of external system drivers, [ExternalSystem](#externalsystem) objects.

**ExternalSystemArray **is an abstract class contains and manages external system drivers, [ExternalSystem](#externalsystem) objects. Within framework of network, then **ExternalSystemArray** represents your system and [ExternalSystem](#externalsystem) objects represent external system connected with yours. 

You can specify this **ExternalSystemArray** object to be *a server accepting external client*s or *a client connecting to external servers*. Even *both of them* is also possible.

  - [ExternalClientArray](#externalclientarray): A server accepting external clients
  - [ExternalServerArray](#externalserverarray): A client connecting to external servers
  - [ExternalServerClientArray](#externalserverclientarray): Both of them; Accepts external clients and connects to external servers at the same time.

#### ExternalSystem
An external system driver.

The **ExternalSystem** class represents an external system, connected and interact with this sytem. **ExternalSystem** also takes full charge of network communication with the external system has connected. However, handling Invoke messages in **ExternalSystem** is not recommended. Replied Invoke message from the external system is shifted to and processed in children elements of this class, [ExternalSystemRole](#externalsystemrole) objects.

```typescript
namespace samchon.protocol.external
{
	class ExternalSystem 
		extends protocol.EntityDeque<ExternalSystemRole> 
		implements protocol.IProtocol
	{
		// EXTERNAL_SYSTEM HAS COMMUNICATOR
		private communicator_: protocol.ICommunicator;
		
		public replyData(invoke: protocol.Invoke): void
		{
			// HANDLING REPLIED MESSAGE, IT IS NOT HANDLED IN EXTERNAL_SYSTEM
			// THE INVOKE MESSAGE WILL SHIFTED TO EXTERNAL_SYSTEM_ROLE OBJECTS
			// AND THEY WILL PROCESS THE INVOKE MESSAGE
			for (let i: number = 0; i < this.size(); i++)
				this.at(i).replyData(invoke);
		}
	}
}
```

#### ExternalSystemRole
A role belonged to an external system.

The **ExternalSystemRole** class represents a role, what to do. Extends this class and defines methods handling [Invoke message](), which are related the specified role, what to do.

**ExternalSystemRole** can be a *Logical Proxy* for an [ExternalSystem](#externalsystem) which is containing the **ExternalSystemRole**. Of course, the **ExternalSystemRole** is belonged to an [ExternalSystem](#externalsystem). However, if you access an **ExternalSystemRole** from an [ExternalSystemArray](#externalsystemarray) directly, not passing by a belonged [ExternalSystem](#externalsystem), and send an Invoke message even you're not knowing which [ExternalSystem](#externalsystem) is related in, the **ExternalSystemRole** acted a role of proxy.

With the *Logical Proxy*, you can only concentrate on **ExternalSystemRole** itself, what to do with Invoke messages, irrespective of the **ExternalSystemRole** is belonged to which [ExternalSystem](#externalsystem) object. Those pattern is called *Proxy Pattern*.

```typescript
/// <reference path="typings/samchon-framework/samchon-framework.d.ts" />
import samchon = require("samchon-framework");
import protocol = samchon.protocol;

//--------
// MANAGER OF EXTERNAL FILE SERVERS' DRIVERS
//--------
var file_servers: protocol.external.ExternalSystemArray;

var png_data: Uint8Array; // DATA TO SAVE
var invoke: protocol.Invoke = new protocol.Invoke("save", "my_picture", "png", png_data); 
	// MESSAGE TO SEND

//--------
// YOU CAN SEND AN INVOKE MESSAGE WITHOUT SPECIFYING TARGET SYSTEM
// THE ExternalSystemRole OBJECT WILL ACT A ROLE NAMED "PROXY"
//--------
file_servers.getRole("image").sendData(invoke);
```

#### Proxy Pattern
The [ExternalSystemArray](##externalsystemarray) class can use the *Proxy Pattern*. In framework within developer, which external system is being connected or which external system can do something, it's not important. Only interested in developer's perspective is which can be done. Another word: 
  - Developer doesn't interested in which [ExternalSystemRole](#externalsystemrole) is belonged to which [ExternalSystem](##externalsystem).
  - Developers, they're only interested in the [ExternalSystemRole](##externalsystemrole) exists or not.

By using the *logical proxy*, developer doesn't need to know which [ExternalSystemRole](#externalsystemrole) is belonged to which [ExternalSystem](#externalsystem). Just access to an [ExternalSystemRole](#externalsystemrole) via [ExternalSystemArray](#externalsystemarray). Sending and replying Invoke messages, process them in the [ExternalSystemRole](#externalsystemrole) object. The [ExternalSystemRole](##externalsystemrole) objects will subrogate Invoke message I/O instead of related [ExternalSystem](#externalsystem) object.

###### ExternalSystemArray has accessors to ExternalSystemRole objects.
``` typescript
namespace samchon.protocol.external
{
	abstract class ExternalSystemArray 
		extends protocol.EntityDequeCollection<ExternalSystem> 
		implements protocol.IProtocol
	{
		// ACCESSORS TO EXTENRAL_SYSTEM_ROLE OBJECTS
		public hasRole(name: string): boolean;
		public getRole(name: string): ExternalSystemRole;
	}
}
```

###### ExternalSystemRole can subrogate Invoke message I/O.
``` typescript
namespace samchon.protocol.external
{
	abstract class ExternalSystemRole implements protocol.IProtocol
	{
		// LINKED WITH EXTENRAL_SYSTEM OBJECT.
		private system: ExternalSystem;

		public sendData(invoke: protocol.Invoke): void
		{
			// YOU CAN SEND INVOKE MESSAGE 
			// VIA THIS EXTENRAL_SYSTEM_ROLE OBJECT
			this.system.sendData(invoke);
		}

		// ExternalSystem.replyData() SHIFTS INVOKE MESSAGE TO 
		// THIS EXTENRAL_SYSTEM_ROLE OBJECT.
		public abstract replyData(invoke: protocol.Invoke): void;
	}
}
```

###### An example sending Invoke message via Proxy Pattern.
```typescript
/// <reference path="typings/samchon-framework/samchon-framework.d.ts" />
import samchon = require("samchon-framework");
import protocol = samchon.protocol;

//--------
// MANAGER OF EXTERNAL FILE SERVERS' DRIVERS
//--------
var file_servers: protocol.external.ExternalSystemArray;

var png_data: Uint8Array; // DATA TO SAVE
var invoke: protocol.Invoke = new protocol.Invoke("save", "my_picture", "png", png_data); 
	// MESSAGE TO SEND

//--------
// YOU CAN SEND AN INVOKE MESSAGE WITHOUT SPECIFYING TARGET SYSTEM
// THE ExternalSystemRole OBJECT WILL ACT A ROLE NAMED "PROXY"
//--------
file_servers.getRole("image").sendData(invoke);
```

## Derived Classes
#### ExternalSystemArray
###### ExternalClientArray
###### ExternalServerArray
###### ExternalServerClientArray
#### ExternalSystem
###### ExternalServer

#### Naming Rule

## Derived Modules
#### Parallel System
On top of this External System, 

#### Distributed System
#### Slave System

## Example Project
#### Interaction
![Conceptual Diagram](http://samchon.github.io/framework/images/design/conceptual_diagram/interaction.png)

**Interaction** is an example implemented *Tree-structured Distributed & Parallel Processing System*. The Interaction provides ultimate guidance; how to use *External System* and its derived modules.

[**Go to the Interaction**](Examples-Interaction)