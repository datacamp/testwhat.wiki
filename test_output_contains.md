
    test_output_contains(expr,
                         times = 1,
                         incorrect_msg = NULL)

`test_output_contains()` executes the `expr` - an R expression as a string that you specify - and records the output it generates. Next, it tries to match this output to the output that the student generated with his or her submission. With `times` you can specify how often this match should occur, and with `incorrect_msg` you can override the automatically generated message in case the test failed.

**`test_output_contains()` is used very often, typically to check if the student correctly printed out a variable, whatever its class**. It is also pretty robust to different solutions: how people end up printing the variable doesn't matter, as long as the output contains the correct info it's all good.

**WATCH OUT:** `test_output_contains()` is only appropriate to test _textual output_, so actual printouts to the console. It will not work to test function calls that do not generate any output, or that generate plot output. Using, for example, `test_output_contains("hist(mtcars$mpg)")` to test whether a student correctly created a histogram of the `mpg` column of `mtcars` makes no sense: the `hist()` function does not generate textual output that can be captured with `capture.output()`.

### Example 1

Suppose you want the student to print out the fourth row of the `mtcars` data frame. The solution would look as follows:

		*** =solution
		```{r}
		# Print out the fourth row of mtcars
		mtcars[4, ]
		```

To test whether the student correctly printed out this data, you can use the following SCT:

		*** =sct
		```{r}
		test_output_contains("mtcars[4, ]",
		                     incorrect_msg = "Have you used `[4, ]` to print out the fourth row of `mtcars`?")
		success_msg("Nice job!")
		```

You simply pass the expression that would generate the correct printout as an expression, and `test_output_contains()` takes care of the rest. You can also use a custom `incorrect_msg` to give meaningful feedback to the student.

Note: the `check_*()` alternative of this SCT:

        *** =sct
        ```{r}
        ex() %>% check_output_expr("mtcars[4, ]", missing_msg = "Have you used ... ")
        ```

### Caution

You have to make sure that the expression you pass to `test_output_contains()` can be executed without issues. If an error occurs when `test_output_contains` executes `expr`, a backend error will be generated.

Say you want the student to print out an object `x` that he or she had to create themselves. In this case, you have to make sure that `x` exists and is correct (with `test_object()`) before you use `test_output_contains("x")` to check if it was correctly printed out.
