    test_function_definition(name,
                             function_test = NULL,
                             body_test = NULL,
                             undefined_msg = NULL,
                             incorrect_number_arguments_msg = NULL)

In more advanced courses, you'll sometimes want students to define their own functions. With `test_function_definition()` it is possible to test such user-defined functions in a robust way.

### Example 1

Suppose you want the student to define a function, `my_fun()`, that calculates the sum of the absolute values of the two arguments you pass it. This function should then be called on the number 3 and -5 and stored in a variable `out`. Have a look at the sample and solution code for such an exercise:

    *** =sample_code
    ```{r}
    # Define my_fun


    # Create the variable out

    ```

    *** =solution
    ```{r}
    # Define my_fun
    my_fun <- function(a, b) {
    	abs(a) + abs(b)
    }

    # Create the variable out
    out <- my_fun(3, -5)
    ```

    *** =sct
    ```{r}
    test_function_definition("my_fun",
                             function_test = {
                               test_expression_result("my_fun(1,2)")
                               test_expression_result("my_fun(-1,2)")
                               test_expression_result("my_fun(1,-2)")
                               test_expression_result("my_fun(-1,-2)")
                             },
                             body_test = {
                               	test_function("abs", index = 1)
                                test_function("abs", index = 2)
                             })
    test_correct({
      test_object("result")
    }, {
      test_function("my_fun")
    })

    success_msg("Nice one! Notice how the result of `my_fun()` will always be positive.")
    ```

`test_function_definition()` does several things:

- First, it checks whether `my_fun()` was defined by the student.
- Next, it uses `test_expression_result()` to check whether calling `my_fun(1,2)` inside the student environment gives the same result as calling `my_fun(1,2)` in the solution environment. This is a robust way of checking the function definition, as it makes abstraction of function arguments and underlying implementation of the function. It does the same for some other calls of `my_fun()`.
- If some of the tests defined in `function_test` fail, the tests in `body_test` are run. The body test is executed as if the body of the function was the only code in the student submission. If, for example, the student used `abs()` outside the function definition, this would be ignored. Notice here that no arguments are specified. If we did this, `test_function()` would compare the actual values of the arguments. This is information that is not available, as `a` and `b` are not variables that are available in the workspace, only in the scope of the function. If all of the calls in `body_test` pass, the tests in `function_test` are executed again, this time not silently, and thus able to generate feedback messages.

For completeness, we've also added a `test_correct()` construct that uses `test_object()` and `test_function()` is used. Again, no arguments are specified in `test_function()`, as the exercise did not specify the names of the arguments to use. This call thus only tests if `my_fun()` was called, not if it was called with the correct inputs.

As usual, `test_function_definition()` can generate messages that you can override: `undefined_msg` is used when the function is not defined; `incorrect_number_arguments_msg` is used when the number of arguments in the user-defined function does not correspond to the number of arguments in the solution-defined function. For other feedback messages, you can use the message arguments of the functions that you use in the sub-SCTs (`function_test` and `body_test`).

Note: the alternative SCT with `check_*()` functions:

    *** =sct
    ```{r}
    fundef <- ex() %>% check_fun_def("my_fun")
    fundef %>% check_arguments()
    fundef %>% check_call(1, 2) %>% check_result()
    fundef %>% check_call(-1, 2) %>% check_result()
    fundef %>% check_call(1, -2) %>% check_result()
    fundef %>% check_call(-1, -2) %>% check_result()
    body <- fundef %>% check_body()
    body %>% check_function("abs", index = 1)
    body %>% check_function("abs", index = 2)
    test_correct(ex() %>% check_object("result") %>% check_equal(),
                 ex() %>% check_function("my_fun"))
    ```
