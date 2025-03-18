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
