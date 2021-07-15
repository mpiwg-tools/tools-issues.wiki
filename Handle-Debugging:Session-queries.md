## Session queries
```C
int mpidbg_session_query(mqs_process *process,
                      mqs_taddr_t session,
                      struct mpidbg_session_handle_t **handle);
```

```C
int mpidbg_get_num_sessions(mqs_process *process,
                      int *num_sessions);
```

```C
int mpidbg_get_nth_session(mqs_process *process,
                      int nth_session,
                      struct mpidbg_session_handle_t **handle);
```

```C
int mpidbg_session_query_num_psets(struct mpidbg_session_handle_t *handle,
                      int *num_psets);
```


pset is allocated using the alloc callback, caller must free the buffer.

Example for pset: "mpi://WORLD"
```C
int mpidbg_session_query_nth_pset(struct mpidbg_session_handle_t *handle,
                      char **pset);
```

```C
int mpidbg_session_query_group_for_pset(struct mpidbg_session_handle_t *handle,
                      const char *pset,
                      struct mpidbg_group_handle_t *group_handle);
```



Free a handle returned by the mpidbg_session_query() function or any other query function.
```C
int mpidbg_session_handle_free(struct mpidbg_session_handle_t *handle);
```