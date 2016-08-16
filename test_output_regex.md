
    test_output_regex(pattern,
                      fixed = FALSE,
                      times = 1,
                      incorrect_msg = NULL)


** NOTE: this function will no longer be available in the future to keep consistency! **

`test_output_regex()` enables you to check for patterns or literal matches in the output the student generated with his or her submission. Where `test_output_contains()` executes the `expr` argument you pass it and then tries to match it to the student's output, the `test_output_regex()` function doesn't perform any execution: it simply looks for matches for the `pattern` you specify. With `fixed` you can control whether the match should be literal (no regex). With `times` you can specify how often a match should be found. As usual, you can use `incorrect_msg` to override the automatically generated feedback message in case of a failure.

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
    test_output_regex("[M|m]y name is [a-zA-Z]+?",
                      incorrect_msg = "Have you printed out your name?")
    success_msg("Nice job!")
    ```

The regex allows you to allow both `my` and `My`, and to allow any name, as long as its first character is a letter and there's at least one such character.

### More info

[Click here to learn more about regular expressions in R](https://stat.ethz.ch/R-manual/R-devel/library/base/html/regex.html).
