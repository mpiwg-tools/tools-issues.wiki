## Request queries
What to solve:
```C
typedef ompi_request_.._t * MPI_Request;
typedef int MPI_Request;
int MPI_Allreduce(const void *sendbuf, void *recvbuf, int count,
                         MPI_Datatype datatype, MPI_Op op, MPI_Comm comm);

int MPI_Iallreduce(const void *sendbuf, void *recvbuf, int count,
                         MPI_Datatype datatype, MPI_Op op, MPI_Comm comm, MPI_Request* req);

MPI_Wait(req, ...)
```
Use case: stopped at `MPI_Allreduce`, what is `op`?
Or: stopped at `MPI_Wait`, what op was used in the non-blocking reduction call?


These functions are analogous to the mpidbg_comm_* functions, but
   for MPI_Op. 
```C
int mpidbg_request_query(mqs_process *process,
                         mqs_taddr_t op,
                         struct mpidbg_op_handle_t **handle);
```
### Basic query function:
```C
mpidbg_request_query_basic(struct mpidbg_op_handle_t *handle,
                           enum mpidbg_op_info_bitmap_t *op_bitflags,
 --- TODO: More general information? codeptr?
                           
);
```

2022/2/17: Probably reuse/modify Function to query the list of predefined data types:

```C
int mpidbg_op_query_predefined_map(mqs_process *process,
                                    struct mpidbg_name_map_t **mpidbg_type_name_map,
                                    int *num_elements);

enum mpidbg_type_bitmap_t{
  MPIDBG_TYPE_KIND_INT = 0x1,
  MPIDBG_TYPE_KIND_UINT = 0x2,
  MPIDBG_TYPE_KIND_FLOAT = 0x4,
  MPIDBG_TYPE_KIND_COMPLEX = 0x8,
  MPIDBG_TYPE_KIND_NONTRIVIAL = 0x10, // use the combiner to get the structure (MPI_DOUBLE_INT)
  MPIDBG_TYPE_LANG_C = 0x100,
  MPIDBG_TYPE_LANG_FORTRAN = 0x200
};

struct mpidbg_name_map_t {
    /* Name of the handle */
    char *map_name;
    mqs_taddr_t reduction_function; // for user-defined reduction

    /* Handle that the name corresponds to.  Will be 0/NULL if there
       is no corresponding back-end object. */
    mqs_taddr_t type_c_handle; // allways C handle value
    int64 type_fortran_handle;
    enum mpidbg_type_kind_t kind;
};