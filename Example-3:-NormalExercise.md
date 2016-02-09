Suppose an exercise asks the student to write an if test that checks whether a variable `x` is `TRUE`. If so, it should print `"x is TRUE!"`. Else, it should print, `"x is not TRUE!"`:

    *** =solution
    ```{r}
    x <- TRUE
    if(x) {
      print("x is TRUE!")
    } else {
      print("x is not TRUE!")
    }
    ```

Proposed SCT:

    *** =sct
    ```{r}
    test_object("x") # to check whether x was correctly defined
    test_if_else(if_cond_test = test_student_typed("x"),
                 if_expr_test = test_function("print", "x"),
                 else_expr_test = test_function("print", "x"))
    success_msg("Great job!")
    ```

The `test_if_else()` function parses the if-else statement and allows you to write test blocks for each part specifically. For example, in the tests you specify in the `if_cond_test` part, `testwhat` only considers that code that was found in the `condition` part of the `if` test, i.e. `x` in the case of the solution. `test_student_typed("x")` thus only checks whether `x` was typed inside the condition of the `if` test. The same thing holds for `if_expr_test` and `else_expr_test`.

For testing `for` and `while` loops, you can use `test_for_loop()` and `test_while_loop()` in a similar way; check out the in-package documentation for examples and explanation.