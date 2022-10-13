### Use cases
Provide API similar to MPI_Get_count, MPI_Get_elements

For case of missing debug information, also access to MPI_SOURCE, MPI_TAG, and MPI_ERROR should be provided with a query function.


## Status queries
These functions are analogous to the mpidbg_comm_* functions, but
   for MPI_Status. 
```C
int mpidbg_status_query(mqs_process *process,
                        mqs_taddr_t status,  // Address of the MPI_status 
                        int language, // MPIDBG_TYPE_LANG_C or MPIDBG_TYPE_LANG_FORTRAN 
                        struct mpidbg_status_handle_t **handle);
```
Free a handle returned by the mpidbg_status_query() function.
```C
int mpidbg_status_handle_free(struct mpidbg_status_handle_t *handle);
```