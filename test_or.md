    test_or(...,
            incorrect_msg = NULL)

This function simply tests whether one of the sub-SCTs you specify inside it passes. If such as a sub-SCT is a single function, you can simply pass the function call as is. If you want to include multiple functions in a sub-SCT, use curly brackets (see the `test_correct()` article for an example on this). 

Suppose you want to check whether people correctly printed out any integer between 3 and 7. A solution could be:

    *** =solution
    ```{r}
    print(4)
    ```

To test this in a robust way, you could use `test_output_regex()` with a suitable regular expression that covers everything, or you can use `test_or` with three separate `test_output_contains()` functions.

    *** =sct
    ```{r}
    test_or(test_output_contains('4'),
            test_output_contains('5'),
            test_output_contains('6'))
    success_msg("Nice job!")
    ```

If all of the SCTs that you pass fail, the feedback that the first sub-SCT generated is presented to the student. If you want to override the message that is shown if all sub-SCTs fail, you can manually specify `incorrect_msg` inside `test_or`:

    *** =sct
    ```{r}
    test_or(test_output_contains('4'),
            test_output_contains('5'),
            test_output_contains('6'),
            incorrect_msg = "Just print out either 4, 5, or 6")
    success_msg("Nice job!")
    ```

You can consider `test_or()` a logic-inducing function. The different calls to `testwhat` functions that are in your SCT are actually all tests that _have_ to pass: they are `AND` tests. With `test_or()` you can add chunks of `OR` tests in there.
