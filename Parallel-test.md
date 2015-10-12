## Developlent plan

* When MPI is used, all tests are run with mpiexec or similar.
* ADD_ELMER_TEST macro will be modified so that the list of number of tasks used in the test is added as an optional argument.
* RUN_ELMER_TEST macro needs an additional argument which determines if the ElmerGrid is executed or an existing mesh is used.
* ElmerGrid calls that generate non-partitioned mesh are done in runtest.cmake file of each test if needed.
* RUN_ELMER_TEST macro executes the ElmerGrid commands that partition the mesh with given numbers of partitions.


