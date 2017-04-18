#### Interface Requirements
- Should cover the capabilities of current MPI Peruse implementations
- Should be thread safe

#### Callback requirements (adopted from PERUSE for now)
- When a callback is invoked, it is undefined if the MPI library is under a lock or not and the callback code should not make any assumptions about the lock state of the MPI library
- Callbacks should be prepared to be invoked from different threads when used with MPI implementations with independent progress engine using internal system threads
- Callbacks should be signal safe as some MPI libraries use signals for their progress engine and the callback can be invoked from within a signal handler
- Callbacks should not make any MPI library calls with the exception of MPI timing routines (`MPI_Wtime()`, `MPI_Wtick()`, and potential successors).
- Callbacks should not hold any locks that are placed around MPI calls in the main code.
- Callbacks should be limited to read-only operations on MPI_T event handles.
- Event information could be encoded as an array of datatypes.

#### State of discussion
- Callback info must enable unambiguous identification to which thread/process it belongs to
- The callback information should contain pointer (void*) to tool-specific storage that was provided to MPI by the tool during event registration
- Event subsystem is initialized with ``MPI_T_init_thread``
- Support different event modes
  - Synchronous: The event-specific callback is triggered and the tool can consume the callback information directly.
  - Asynchronous: Event information is buffered and callback information may comprise more than one event (events need timestamps)
    - use a ring-buffer? how to handle overflows?

#### Open Questions
- How to describe the datatype provided callback information, if there are no predefined/standardized events
  - Should we have something like ``basic`` information that can be queried on every event?
    - Which information should be part of it?
- Should we semantically connect events through the definition of stages? How would those stages be queried?

#### Meeting Notes
- [April 13, 2017 Meetings Notes](Notes-2017-04-13)
- [March 30, 2017 Meeting Notes](Notes-2017-03-30)
- [March 16, 2017 Meeting Notes](Notes-2017-03-16)
- [February 28, 2017 Forum WG Meeting Notes](Notes-2017-02-28)
- [January 19, 2017 Meeting Notes](Notes-2017-01-19)
- [January 5, 2017 Meeting Notes](Notes-2017-01-05)
- [December 6, 2016 Meeting Notes](Notes-2016-12-06)
- [September 21, 2016 Meeting Notes](Notes-2016-09-21)
- [Aug 4, 2016 Meeting Notes](Notes-2016-08-04) 
- [July 21, 2016 Meeting Notes](Notes-2016-07-21) 
- [June 7, 2016 Forum WG Meeting Notes](Notes-2016-06-07-1) 
- [May 26, 2016 Meeting Notes](Notes-2016-05-26)
- [May 12, 2016 Meeting Notes](Notes-2016-05-12)
- [April 14, 2016 Meeting Notes](Notes-2016-04-14)
- [March 24, 2016 Meeting Notes](Notes-2016-03-24) 
- [March 1, 2016 Forum WG Meeting Notes](Notes-2016-03-01) 

#### References
- [MPI Peruse Spec 2.0](attachments/MPI-Peruse2.0.pdf)