# What we want to solve
## Requests

```C
typedef ompi_request_.._t * MPI_Request;
typedef int MPI_Request;
int MPI_Irecv(void *buf, int count, MPI_Datatype datatype, int source,
              int tag, MPI_Comm comm, MPI_Request *request);
int MPI_Wait(MPI_Request *request);


MPI_Request request;
MPI_Irecv(..., &request);
...
MPI_Wait(&request);
```

> Assume execution is stopped in `MPI_Wait`: What is the request?

* Provide information about the kind of communication -> query basic information
* Where was it started? -> codeptr?
* Who is communication partner? -> rank, communicator

## Buffer usage / datatypes

```C
typedef ompi_datatype_.._t * MPI_Datatype;
typedef int MPI_Datatype;
int MPI_Isend(void *buf, int count, MPI_Datatype datatype, int dest,
              int tag, MPI_Comm comm, MPI_Request *request);

MPI_Isend(buf, count, type, ...);
```
> What is the content of `buf`?

* Basically allow a typecase like: (type[count])buf
* Provide access to the MPI view on data