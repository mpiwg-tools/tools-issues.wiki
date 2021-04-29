## Window queries
These functions are analogous to the mpidbg_comm_* functions, but
   for MPI_Win. 
```C
int mpidbg_win_query(mqs_process *process,
                     mqs_taddr_t win,
                     struct mpidbg_win_handle_t **handle);
```
Free a handle returned by the mpidbg_win_query() function.
```C
int mpidbg_win_handle_free(struct mpidbg_win_handle_t *handle);
```