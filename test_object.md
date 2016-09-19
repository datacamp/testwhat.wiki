
    test_object(name,
                eq_condition = "equivalent",
                eval = TRUE,
                undefined_msg = NULL,
                incorrect_msg = NULL)

`test_object()` enables you to test whether a student correctly defined an object.

As explained on the [wiki home](https://github.com/datacamp/testwhat/wiki), both the student's submission as well as the solution code are execute, in separate environments. `test_object()` looks at these environments and checks if the object specified in `name` is available in the student environment. Next, it checks whether the object in the student and solution environment correspond. In case of a failure along the way, `test_object()` will generate a meaningful feedback message that you can override.

### Example 1

Suppose you want the student to multiply 3 and 5 and to store the result in `x`.  A solution to this exercise would be the following:

    *** =solution
    ```{r}
    # Create the variable x
    x <- 3 * 5
    ```

You don't care too much about how `x` was created, as long as it's defined and refers to the correct value. To test this robustly, you can use `test_object()` in your SCT:

    *** =sct
    ```{r}
    test_object("x")
    success_msg("Nice job!")
    ```

The `check_*()` version of this SCT:

    *** =sct
    ```{r}
    ex() %>% check_object("x") %>% check_equal()
    success_msg("Nice job!")
    ```

`test_object()` will check if the variable `x` is defined and has the same value as `x` has in the solution environment. All of the following student submissions will be accepted by `test_object()`:

- `x <- 15`
- `x <- 12 + 3`
- `x <- 3; x <- x + 12`

How the object `x` came about does not matter: only the end result, the actual content of `x`, matters.

### Example 2: `eval`

Inside `test_object()`, `eval = TRUE` by default; if you set it to `FALSE`, only the existence of the object `x` will be checked; its content will not be compared to the object `x` that's in the solution environment.

Say that you want the student to create an object `x`, but you don't care what the contents of the variable are:

    *** =solution
    ```{r}
    # Create an arbitrary object x
    x <- 123
    ```

To check this:

    *** =sct
    ```{r}
    test_object("x", eval = FALSE)
    success_msg("Arbitrary, I like that.")
    ```

For the `check_*()` version of this SCT, simply remove the `check_equal()` part:

    *** =sct
    ```{r}
    ex() %>% check_object("x")
    success_msg("Arbitrary, I like that.")
    ```

### Example 3: `eq_condition`

The argument `eq_condition` becomes important when working with data structures that can contain names, such as vectors and lists. Suppose you have the following solution:

    *** =solution
    ```{r}
    # Create the list l
    l <- list(a = 2, b = 3, c = 4)
    ```

To test this list, you can use:

    *** =sct
    ```{r}
    test_object("l")
    success_msg("Nice job!")
    ```

`eq_condition = "equivalent"` by default, meaning that the names of the data structure are not checked. If the student creates a list `l` as follows:

```R
l <- list(d = 2, e = 3, f = 4)
```

it will also be accepted. If you set `eq_condition = "equal"`, the data structure's attributes, such as its names, are also checked. If you use `test_object("l", eq_condition = "equal")` the student submission above will not be accepted.

Finally, like with every SCT function, you can return custom feedback using `undefined_msg` and `incorrect_msg`. The former controls the message in case the object was not defined, the latter controls the message if the object was defined but not correct when comparing to the same object in the solution environment.

### Example 3: Automated feedback messages

Just like for `test_function()`, the automatic messages that are generated when the student makes mistakes of different kinds is continuously improved to be as insightful as possible. For example, when the solution expects:

```
x = 123
```

but the student submits:

```
x = "123"
```

An SCT that contains `test_function("print", args = "x")` will mention: "`x` is a character string, while it should be a number.". When comparing character strings between student and solution, this comparison goes further, hinting about potential incorrect capitalization, incorrect spacing, incorrect punctuation or possible typos.

