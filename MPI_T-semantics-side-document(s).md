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
