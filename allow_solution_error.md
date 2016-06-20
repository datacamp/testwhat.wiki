
    allow_solution_error()

In some cases, you may want the student to submit code that intentially throws errors. For example, you want the student to define a function that throws an error if the input arguments are not in the correct format, and next you want the student to call this functoin, hence throwing the error.

By default, DataCamp's R backend does not allow solutions that lead to an error. To suppress this backend error, you can use:

    *** =pre_exercise_code
    ```{r}
    allow_solution_error()
    ```

This tells the backend that the solution code will generate an error when executed.