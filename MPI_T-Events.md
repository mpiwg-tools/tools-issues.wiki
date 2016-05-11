#### Requirements
- Should cover the capabilities of current MPI Peruse implementations
- Should be thread safe

#### State of discussion
- Callbacks may be triggered on different threads than the one that registered for this event
  - All communication events may trigger callbacks on the progress thread
  - Progress thread should either have an exclusive stream for each thread that registered for an event, or a shared stream.
- Callback info must enable unambiguous identification to which thread/process it belongs
- The callback information should contain pointer (void*) to tool-specific storage that was provided to MPI by the tool during event registration

- Support different event modes
  - Synchronous: The event-specific callback is triggered and the tool can consume the callback information directly.
  - Asynchronous: Event information is buffered and callback information may comprise more than one event (events need timestamps)
    - use a ring-buffer? how to handle overflows?

#### Meeting Notes
- [April 14, 2016 Meeting Notes](Notes-2016-04-14)
- [March 24, 2016 Meeting Notes](Notes-2016-03-24) 
- [March 1, 2016 Forum WG Meeting Notes](Notes-2016-03-01) 

#### References
- [MPI Peruse Spec 2.0](attachments/MPI-Peruse2.0.pdf)