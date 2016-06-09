
	test_error(incorrect_msg = NULL) 

When student submit their code, it's possible that there's a runtime error. Maybe he or she didn't create a variable or misspelled a function name. `test_error()` allows you to check the result of executing the student's code: if there's an error in there, `test_error()` will fail and present a message to the student with the error message. In addition, it will also highlight the line on which the error was made.

Unlike other `testwhat` functions, specifying `incorrect_msg` does not override the message that `test_error()` generates automatically. Instead, `incorrect_msg` is appended to this message, so you should think of it as an additional clarification. Note, however, that every error, whatever its origin, is captured by `test_error()`, and you cannot define different `incorrect_msg` additions for different cases.

Typically you simply use `test_error()` without additional arguments, and you place it right before the `success_msg()` so that you only check for errors after other tests passed. If you put `test_error()` at the top of the SCT, every submission that contains an error will fail at the first line of the SCT, hence not making the feedback very informative. `test_error()` simply takes the error R generated (which is typically not very helpful), while other SCT functions can tell you which object wasn't correctly created, which function wasn't correctly called, etc.

### Example 1

Suppose you want the student to create a variable `x`, equal to 3, and you don't want him or her to add any code that contains an error. A solution to this exercise could be the following:

    *** =solution
    ```{r}
    # Create x
    x <- 3
    ```

An SCT to go with this exercise could be:

    *** =sct
    ```{r}
    test_object("x")
    test_error()
    success_msg("Very good!")
    ```

Here, `test_object()` first checks if `x` is defined and corresponds to the `x` in the solution environment. Next, `test_error()` checks the results of executing the student code and looks for errors. Finally, `success_msg()` specifies a congratulatory message.
