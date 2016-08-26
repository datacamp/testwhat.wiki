
    test_student_typed(strings,
                       fixed = TRUE,
                       times = 1,
                       not_typed_msg = NULL)

`test_student_typed()` will look through the student's submission to find a match with the string or strings specified in `strings`. With `fixed` you can declare whether or not to use regular expressions. `fixed = TRUE`, the default, will consider the strings you pass as actual strings that have to be found exactly in the student's submission. If `fixed = FALSE`, the strings are used as regular expressions for which a match is sought. `times` tells how often (one of) the string(s) should be matched.

Before a match is sought, the student submission as well as the `strings` argument is 'cleaned up': spaces are removed, all `<-` are replaced by `=`, double strings are changed to single strings, etc. That way, you don't have to code all equivalent options.

### Caution

It is often tempting to use `test_student_typed()` as it's straightforward to use, but **you should avoid using this function**, as it imposes severe restrictions on how a student can solve an exercise. Often, there are many different ways to solve an exercise. Unless you have a very advanced regular expression or list a bunch of options, `test_student_typed()` will not be able to accept all these different approaches. **Always think about better ways to test a student submission before you resort to `test_student_typed()`**.

### Example 1

Suppose you want to check whether a student coded a SQL expression correctly:

    *** =solution
    ```{r}
    # Create the correct SQL expression
    x <- "SELECT posts FROM tweets WHERE n_char > 10"
    ```

The student can solve this in many ways, all of which should be accepted:

- `x <- "select posts from tweets where n_char > 10"`
- `x <- "SELECT posts FROM tweets WHERE n_char > 10"`
- `x <- "SELECT posts from tweets where n_char > 10"
- ...

You can thus write the following SCT. In `strings` you specify a vector with all options. `fixed` can remain the default because you don't want to use regular expressions. `times = 1` is also fine, because we don't want multiple matches. Finally, you can chose to override the `not_typed_msg` to give a custom message if the student didn't type what you expected.

    *** =sct
    ```{r}
    test_student_typed(c("select posts from tweets where n_char > 10",
                         "SELECT posts FROM tweets WHERE n_char > 10",
                         "SELECT posts from tweets where n_char > 10"),
                       not_typed_msg = "Have you correctly coded the SQL query?")
    success_msg("Great job!")
    ```

However, the above SCT doesn't really cut it. To be really robust to all different ways of coding this query, you'll either want to use regular expressions inside `test_student_typed()` (see example 2) or do a check on the resulting data frame from executing the SQL query (preferable, since than you automatically cover any correct way of doing things).

### Example 2

Suppose you want the student to type the sentence "R is Rsome!", but you want to allow for some small mistakes regarding capitalization and the exclamation mark. The solution looks like this:

		*** =solution
		```{r}
		# Write the sentence in quotes
		"R is Rsome!"
		```

The SCT could look as follows:

		*** =sct
		```{r}
		test_student_typed("^\"[r|R] is [r|R]some!?\"$",
											 fixed = FALSE,
		                   not_typed_msg = "Have you correctly written the sentence `R is Rsome!`?")
    success_msg("Nice job!")
		```

This time, you set `fixed = FALSE`, enabling you to use a regular expression to match the student's submission. All of the following student submission would be accepted by this `testwhat` function call:

- `"R is Rsome!"`
- `"R is Rsome"`
- `"r is Rsome!"`
- `"r is Rsome"`
- `"R is rsome!"`
- `"R is rsome"`
- `"r is rsome!"`
- `"r is rsome"`

In this case, the regular expression is way better than specifying all of these options in a vector that you pass to `strings`, which is tedious and error-prone.

### Example 3: `check_code()`

The `check_*()` equivalent of `test_student_typed()` is `check_code()`, with the difference that by default, `check_code()` uses regex patterns (to enforce this good practice.).

The SCT of example 2 would thus be converted into:

    *** =sct
    ```{r}
    test_student_typed("^\"[r|R] is [r|R]some!?\"$",
                       missing_msg = "Have you correctly written the sentence `R is Rsome!`?")
    success_msg("Nice job!")
    ```

Notice that here, `fixed = FALSE` is not necessary, because by default, `fixed = FALSE` inside `check_code()`.

### More info

[Click here to learn more about regular expressions in R](https://stat.ethz.ch/R-manual/R-devel/library/base/html/regex.html).


