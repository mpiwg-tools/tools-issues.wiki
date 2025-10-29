# Overview

Collection of info about existing MPI_T semantics in the main implementations of MPI, such that we can build a (set of?) side documents describing known semantics and providing an implementation-independent way to access (some) MPI_T entities.

# Namespacing

* Need to reserve some namespace for use by side doc-specified events/variables with semantic content
* Within that namespace: reserve sub-namespaces for individual side docs/groups of events? e.g. MPIT_PERUSE_EVENT_FOO, MPIT_INTERNALDEBUG_PVAR_BAR, etc.

# PERUSE events

## Pt2Pt

* EVENT_MESSAGE_ARRIVED
* EVENT_SEARCH_POSTED_BEGIN
* EVENT_SEARCH_POSTED_END
* EVENT_SEARCH_UNEX_BEGIN
* EVENT_SEARCH_UNEX_END
* EVENT_POSTED_INSERT
* EVENT_POSTED_REMOVE
* EVENT_UNEX_INSERT
* EVENT_UNEX_REMOVE
* EVENT_TRANSFER_BEGIN
* EVENT_TRANSFER
* EVENT_TRANSFER_END
* EVENT_RECEIVE_CANCELED
* EVENT_REQUEST_FREE
* EVENT_REQUEST_ACTIVATE
* EVENT_REQUEST_COMPLETE

Mapping from Peruse to proposed MPI_T event names:

| Peruse event name| Proposed MPI_T event name | Description |
| -------- | -------- | -------- |
| PERUSE_COMM_REQ_ACTIVATE | EVENT_REQUEST_ACTIVATE   | 
| PERUSE_COMM_REQ_MATCH_UNEX |    | 
| PERUSE_COMM_REQ_INSERT_IN_POSTED_Q | EVENT_POSTED_INSERT   | 
| PERUSE_COMM_REQ_REMOVE_FROM_POSTED_Q | EVENT_POSTED_REMOVE   | 
| PERUSE_COMM_REQ_XFER_BEGIN | EVENT_TRANSFER_BEGIN   | 
| PERUSE_COMM_REQ_XFER_END | EVENT_TRANSFER_END   | 
| PERUSE_COMM_REQ_COMPLETE | EVENT_REQUEST_COMPLETE   | 
| PERUSE_COMM_REQ_NOTIFY |    | 
| PERUSE_COMM_MSG_ARRIVED | EVENT_MESSAGE_ARRIVED   | 
| PERUSE_COMM_MSG_INSERT_IN_UNEX_Q | EVENT_UNEX_INSERT   | 
| PERUSE_COMM_MSG_REMOVE_FROM_UNEX_Q | EVENT_UNEX_REMOVE   | 
| PERUSE_COMM_MSG_MATCH_POSTED_REQ |    |
| PERUSE_COMM_SEARCH_POSTED_Q_BEGIN | EVENT_SEARCH_POSTED_BEGIN | 
| PERUSE_COMM_SEARCH_POSTED_Q_END | EVENT_SEARCH_POSTED_END | 
| PERUSE_COMM_SEARCH_UNEX_QUEUE_BEGIN | EVENT_SEARCH_UNEX_BEGIN | 
| PERUSE_COMM_SEARCH_UNEX_Q_END | EVENT_SEARCH_UNEX_END | 
|                               | EVENT_RECEIVE_CANCELED |
|                               | EVENT_REQUEST_FREE |
|                               | EVENT_TRANSFER |



## RMA

* EVENT_LOCK_ACQUIRED
* EVENT_LOCK_RELEASED
* EVENT_PUT_STARTED
* EVENT_PUT_COMPLETE
* EVENT_GET_STARTED
* EVENT_GET_COMPLETE
* EVENT_FLUSH_STARTED
* EVENT_FLUSH_COMPLETE
* EVENT_PSCW_EXPOSE_START
* PSCW_EXPOSE_COMPLETE
* EVENT_PSCW_ACCESS_START
* EVENT_PSCW_ACCESS_COMPLETE
* EVENT_FENCE

## API comparison

### Event queries

Both APIs have a mechanism to query available event by name:

- Peruse: `int PERUSE_Query_event(const char *event_name, int *event)`, input `event_name`, returns an 'event descriptor' in  `event`. Event descriptors are named constants, like `PERUSE_COMM_REQ_ACTIVATE`.
- MPI_T: `int MPI_T_event_get_index(const char *name, int *event_index)` Input `name`, returns the event index in `event_index`. The MPI implementation register events dynamically at runtime and assign incremental indices. During one program run, an existing event does not change its index and is not removed. 

**Proposal**:
 - Prescribe standardized names for the new MPI_T events
 - Do not constrain the indices
 - Query events by name, do not add named constants for the events

**Proposal**: All events are available after `MPI_Init`

### Naming scheme

- Peruse: 
    - Namespace `PERUSE_` for all events
    - Sub-namespace `COMM` for events associated with an MPI communicator. No other sub-namespaces are defined yet.
    - Additional sub-sub namespaces `REQ`, `MSG`, or `SEARCH`
        - `REQ` for events that are triggered by a user call to MPI (`MPI_Send`, `MPI_Irecv`, `MPI_Wait`, ...)
        - `MSG` for events that are not directly triggered by the user call  (mainly 'unexpected' messages, e.g. due to a late receiver)
        - `SEARCH` for events related to searches in the message queues

### Peruse Scope

Peruse has a concept of scope for the queue-related events (`PERUSE_COMM_SEARCH_`). Scope is one of ` PERUSE_GLOBAL`, `PERUSE_PER_COMM`, `PERUSE_PER_TAG`, `PERUSE_PER_SOURCE`, or `PERUSE_PER_PEER` and is identical for all queue events.  The scope can be queried with `int PERUSE_Query_queue_event_scope (int *scope)`.
Scope is not meaningful for the other events.

The MPI_T scope attribute of control variables is not related to this.

**Proposal**: This could be returned as an 'info'-key

## Event translation

`MPI_T_event_get_info` returns (sometimes in multiple consecutive arguments) this information:

  - event name (arguments: name, name_len)
  - verbosity
  - event buffer (arguments: array_of_datatypes, array_of_displacements, num_elements)
  - enumtype
  - info
  - event description (arguments: desc, desc_len)
  - bind

This section proposes general rules for these attributes of the new event types.
    
### Event name
See [Naming scheme](#Naming-scheme).

### Verbosity

The `COMM_REQ` and `COMM_MSG` events make only sense in their combination. 
Therefore they should all have the same verbosity (A user still can filter by not registering callbacks for all events). 
The `COMM_SEARCH` events are separate and could use a higher level. 

**Proposal**: 
  - Return `MPI_T_VERBOSITY_TUNER_BASIC` for the `COMM_REQ` and `COMM_MSG` events
  - Return `MPI_T_VERBOSITY_TUNER_DETAIL` for the `COMM_SEARCH` events


### Event buffer

##### MPI_T: 

Inside a callback, following data can be read from an event:

  - event buffer
  - time stamp
  - event source

Also, a pointer to user data defined at callback registration is passed to the callback.
    
##### Peruse: 

Callbacks receive four arguments:
  - The event handle
  - An opaque correlation id
  - A spec object
  - User defined params (given at event registration) 

Via the event handle, callbacks have access to 

  - the event type (via `PERUSE_Event_get`)
  - the object (MPI_Comm) this callback was registered to (via `PERUSE_Event_object_get`)

The correlation id can be used to associate multiple events with the same MPI object (MPI_Request, MPI_Message, etc)
Peruse does not constrain ids, except that they have to be unique for the lifetime of the associated object. 
Correlation ids do not have to be (but can be) MPI handles.
The spec argument contains values of arguments to the original MPI call


**In MPI_T, the bound MPI object (MPI_Comm) is given at creation of a  `MPI_T_event_registration` handle with `MPI_T_event_handle_alloc`.
However, there is no API function to query the bound MPI object from a given registration handle. **

**Proposal**: 
|Argument index | Argument name | Datatype in event buf | Datatype in application | Notes |
| ------ | ------ | ------ | ------ | ------ |
| 0 | Correlation ID | MPI_INT64_T | ? | Needs to be able to hold a pointer |
| 1 | comm | MPI_INT | MPI_Comm | Needs MPI 5.0 handle serialization |
| 2 | buf | MPI_INT64_T | void* |  Needs to be able to hold a pointer | 
| 3 | count | MPI_INT | int | | 
| 4 | datatype | MPI_INT | MPI_Datatype | Needs MPI 5.0 handle serialization |
| 5 | peer | MPI_INT | int | |
| 6 | tag | MPI_INT | int | | 
| 7 | operation | MPI_INT | - | An `MPI_T_enum` should be defined for this |

*Do we really need all that information?*

### Enumtype

**Proposal**:
Define an `MPI_T_enum` type `MPI_T_COMM_SPEC` (or whatever name) that describes the entries of the event buffer.
`MPI_T_ENUM_GET_ITEM(MPI_T_COMM_SPEC, idx, &val, &name, &name_len)`
should return in `val` the buffer index and in `name` the argument name above.

### Info
See [#Peruse-scope](#Peruse-Scope)

**Proposal**: 
  - search queue related events (`COMM_SEARCH_` prefix) provide a key 'QUEUE SCOPE' with possible values 'GLOBAL', 'PER_COMM', 'PER_SOURCE', 'PER_TAG', 'PER_PEER', 'UNDEFINED'
  - leave additional keys  open to the implementation
    
### Bind

The `bind` attribute tells to which type of MPI object an event is bound. This is one of `MPI_T_BIND_NO_OBJECT`, or `MPI_T_BIND_MPI_(COMM|DATATYPE|...)` for the respective handle types. 

All Peruse events bind to a communicator. 

**Proposal**: 
  - `bind` is `MPI_T_BIND_MPI_COMM` for all events. 

## Event definitions

Descriptions of individual events as they would be put into the side-document.
### EVENT_REQUEST_ACTIVATE

Semantics: TODO

| Attribute| Arguments | Value|
| -------- | -------- | -------- |
| Event name     | name, nam_len |"EVENT_REQUEST_ACTIVATE" |
| Verbosity     | verbosity | MPI_T_VERBOSITY_TUNER_BASIC |
| Event buffer | array_of_datatypes, array_of_displacements, num_elements | [], [], 0 |
| Enumtype | enumtype | MPI_T_ENUM_NULL |
| Info object | info | {} + implementation-defined |
| Event description | desc, desc_len | "This event indicates that the MPI library starts processing that would lead to the message transfer specified by the user request." |
| Bound to | bind | MPI_T_BIND_MPI_COMM |

### ... similar for the other events

# PVARs

## MPICH existing MPI_T
## MPICH existing internal
## OMPI existing MPI_T
## OMPI existing internal

# CVARs

## MPICH existing MPI_T
## MPICH existing internal
## OMPI existing MPI_T
## OMPI existing internal
