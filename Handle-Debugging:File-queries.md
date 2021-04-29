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
