## Developlent plan

* When MPI is used, all tests are run with mpiexec or similar.
* ADD_ELMER_TEST macro will be modified so that the list of number of tasks used in the test is added as an optional argument.
* New macro is created for mesh partitioning. The number of partitions is read from the list that was set as an cache variable by the ADD_ELMER_TEST macro. The macro needs the ElmerGrid parameters as an input 
* RUN_ELMER_TEST macro executes the test with the correct numbers of tasks. User can set two environment variables that limit the number of tasks to be used (upper and lower bounds inclusive).

Things to be checked:
* How can we skip tests? Is there an option to have a status skipped instead of fail or ok?


