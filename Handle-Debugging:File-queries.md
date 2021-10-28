## File queries
These functions are analogous to the mpidbg_comm_* functions, but
   for MPI_File. 
```C
int mpidbg_file_query(mqs_process *process,
                      mqs_taddr_t file,
                      struct mpidbg_file_handle_t **handle);
```
Free a handle returned by the mpidbg_file_query() function.
```C
int mpidbg_file_handle_free(struct mpidbg_file_handle_t *handle);
```

### Session query function:

Query a handle returned by mpidbg_file_query() and, if found and
   valid, return the session this communicator was derived from
```C
int mpidbg_file_query_session(struct mpidbg_file_handle_t *handle,
                              struct mpidbg_session_handle_t **file_session);
```