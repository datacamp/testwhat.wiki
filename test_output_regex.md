
    check_output(state,
                 regex,
                 fixed = FALSE,
                 trim = FALSE,
                 times = 1,
                 missing_msg = NULL,
                 append = TRUE)


`check_output()` enables you to check for patterns or literal matches in the output the student generated with his or her submission. Where `test_output_contains()` (or `check_output_expr()`) executes the `expr` argument you pass it and then tries to match it to the student's output, the `check_output()` function doesn't perform any execution: it simply looks for matches for the `pattern` you specify. With `fixed` you can control whether the match should be literal (no regex). With `times` you can specify how often a match should be found. You can use `missing_msg` to override the automatically generated feedback message in case of a failure.

### Example 1

Suppose you want to check whether the student printed out `My name is <name here>`. A solution could look like this:

    *** =solution
    ```{r}
    # Print out your name
    "My name is DataCamp"
    ```

To allow for different names here, you can use the following SCT:

    *** =sct
    ```{r}
    ex() %>% check_output("[M|m]y name is [a-zA-Z]+?",
                          missing_msg = "Have you printed out your name?")
    success_msg("Nice job!")
    ```

The regex allows you to allow both `my` and `My`, and to allow any name, as long as its first character is a letter and there's at least one such character.

### More info

[Click here to learn more about regular expressions in R](https://stat.ethz.ch/R-manual/R-devel/library/base/html/regex.html).
