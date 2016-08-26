
    test_for_loop(index = 1,
                  cond_test = NULL,
                  expr_test = NULL,
                  not_found_msg = NULL)

As the name suggests, you can use `test_for_loop()` to test if a for loop was properly coded. Similar to how `test_if_else()` and `test_while_loop()` works, `test_for_loop()` parses the for loop in the student's submission and breaks it up into its composing parts. Next, it also parses the for loop in the solution solution, and compares the parts between student submission and solution. It does this through sub-SCTs that you specify in `cond_test` and `expr_test`.

### Example 1

Suppose that you want the student to write a for loop that prints out the integers 1 to 10 in separate printouts. It should do this by using an iterator `i` that goes from 1 to 10. A solution could look like this:

    *** =solution
    ```{r}
    # Print out the integers 1 to 10
    for (i in 1:10) {
      print(i)
    }

A suitable SCT for this exercise can be the following:

    *** =sct
    ```{r}
    test_correct(
      test_output_contains("invisible(lapply(1:10, print))",
                           incorrect_msg = "There is still something wrong with your code; have another look."),
      test_for_loop(cond_test = test_student_typed("in 1:10",
                                                   not_typed_msg = "You can use `i in 1:10` to define your for loop."),
                    expr_test = test_function("print", "x", eval = FALSE),
                    not_found_msg = "Make sure to code a for loop in the first place!"))
    ```

This SCT is an example of SCTs in SCTs in an SCT:

- `test_correct()` is the only top-level SCT function: it first checks if the student managed to correctly generate the printouts that were asked for. It does this with `test_output_contains()`: the function executes `invisible(lapply(1:10, print))` and checks if this output is found in the output the student generated.
- If `test_output_contains()` fails, `test_correct()` heads over to the alternative sub-SCT, that contains a call to `test_for_loop()`.
- Inside `test_for_loop()`, yet two other sub-SCTs are defined: `cond_test` and `expr_test`. `cond_test` runs its sub-SCT while only considering the code inside the for loop's condition (in the solution this is `i in 1:10`. `expr_test` runs its sub-SCT while considering only the body of the for loop (in the solution this is `print(i)`. Notice that `test_function()` in the `expr_test` uses `eval = FALSE`. This is to avoid that the actual value that goes behind the variable `i` is checked, and the checking happens on the name `i` itself.
- Also inside `test_for_loop()`, `not_found_msg` is specified. This overrides the automatically generated messages in case no for loop or not enough for loops are found in the student's submission.

As with `test_if_else()` and `test_while_loop()`, the `index` argument specifies which for loop to test. This argument is only necessary if you have multiple for loops that you want to test.

The SCT with `check_*()` functions for this exercise above would look as follows:

    *** =sct
    ```{r}
    test_correct({
      ex() %>% check_output_expr("invisible(lapply(1:10), print))", missing_msg = "There is still something wrong with your code; have another look.")
    }, {
      forloop <- ex() %>% check_for(not_found_msg = "Make sure to code a for loop in the first place!")
      forloop %>% check_cond() %>% check_code("in\\s*1:10", missing_msg = "You can use `i in 1:10` to define your for loop.")
      forloop %>% check_body() %>% check_function("print") %>% check_arg("x") %>% check_equal(eval = FALSE)
    })
    ```
