Suppose an exercise asks the student to define a function, `my_fun()`, that calculates the sum of the absolute values of the numbers. This function should then be called on the number 3 and -5 and stored in a variable `result`.

Solution (with comments as placeholders left out):

    *** =solution
    ```{r}
    my_fun <- function(a,b) {
      abs(a) + abs(b)
    }
    result <- my_fun(3, -5)
    ```

Proposed SCT:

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
                               	test_function("abs")
                             })
    test_correct({
      test_object("result")
    }, {
      test_function("my_fun")
    })
    success_msg("Nice one! Notice how the result of `my_fun()` will always be positive.")
    ```

- `test_function_definition()` does several things:
  + First, it checks whether `my_fun()` was defined by the student.
  + Next, it checks whether calling `my_fun(1,2)` inside the student environment gives the same result as calling `my_fun(1,2)` in the solution environment. This is a robust way of checking the function definition, as it makes abstraction of function arguments and underlying implementation of the function. It does the same for the other calls of `my_fun()`.
  + If some of the tests defined in `function_test` fail, the tests in `body_test` are run (this function used `test_correct()` under the hood). The body test is executed as if the body of the function was the only code in the student submission. If, for example, the student used `abs()` outside the function definition, this would be ignored. Notice here that no arguments are specified. This would make `test_function()` to compare the actual values of the arguments. This is information that is not available, as `a` and `b` are not variables that are defined in the workspace. Also notice that `test_function()` is able to test whether `abs()` was called twice. It infers this from the solution and checks whether the student did the same number of calls.
- Again, the construct of `test_correct()` in combination with `test_object()` and `test_function()` is used. Again, no arguments are specified in `test_function`, as the exercise did not specify the names of the arguments to use. This call thus only tests if `my_fun()` was called, not if it was called with the correct inputs.