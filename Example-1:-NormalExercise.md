Suppose the exercise asks the student to calculate the mean of all single-digit numbers and to assign this result to `m`. This result should also be printed to the console. 

The solution chunk for this exercise could look as follows:


    *** =solution
    ```{r}
    # Calculate the mean of all single digit numbers and assign the result to 'm'
    m <- mean(0:9)

    # print the result to the console
    m
    ```

The following SCT can be written for this exercise:

    *** =sct
    ```{r}
    test_function("mean", args = "x")
    test_object("m")
    test_output_contains("m")
    test_error()
    success_msg("Great job!")
    ```

- `test_function()` tests whether the student has called the function `mean()` with the argument `x`. `testwhat` parses the entire student submission to see whether the functions were called in a similar fashion. The actual value of the arguments is checked: `mean(c(0,1,2:7,8,9))` would also be accepted, for example. There are many additional arguments you can specify for `test_function()`; check the in-package documentation.
- `test_object()` here tests whether the resulting object `m` is defined by the student, and whether its value corresponds to the value `m` in the solution environment.
- `test_output_contains()` checks whether the output that is generated when evaluating the expression `m`, is available in the output the student generated with his or her submission.
- `test_error()` checks whether the student's submission generated an error. 
- Finally, `success_msg()` specifies the success message that has to be displayed in case the student solved the exercise correctly.

There are still some things that can be done better here. Say, for example, that the student chose to calculate the mean with a combination of `sum()` and `length()`, like this:

    vec <- 0:9
    m <- sum(vec)/length(vec)
    m

This should be accepted as well. Only when the object wasn't correct, should the SCT see if the function `mean()` was used, to help the student. This subtlety can be added with `test_correct()`:


    ```{r}
    test_correct({
      test_object("m")
    }, {
      test_function("mean", args = "x")	
    })
    
    test_output_contains("m")
    test_error()
    success_msg("Great job!")
    ```

This code first checks whether the object was correctly defined. If yes, `test_function()` is ignored and the checker goes over to `test_output_contains()`. If not, `test_function()` is run to see what's wrong. It's possible that all of the tests in the second chunk of `test_correct()` pass, although the tests in the first chunk didn't pass. To make sure that a fail happens in this case, the first chunk is run again after the second chunk.

Notice here, that not a single feedback message was specified manually. `testwhat` generated automated feedback messages. The SCT remains crisp and very readable this way. However, it's perfectly possible to override this default feedback messages with custom ones. To customize the `test_output_contains()` function, for example, you can use the SCT below. Notice how you can use Markdown syntax inside the messages: `testwhat` interprets the strings as markdown and converts them to HTML to be shown appropriately in the browser.

    ```{r}
    test_correct({
      test_object("m")
    }, {
      test_function("mean", args = "x")	
    })

    test_output_contains("m", incorrect_msg = "Don't forget to print the value of `m` to the console.")
    test_error()
    success_msg("Great job!")
    ```
