
    test_function(name, 
                  args = NULL, index = 1, 
                  ignore = NULL, allow_extra = TRUE, eval = TRUE, 
                  eq_condition = "equivalent", 
                  not_called_msg = NULL, 
                  args_not_specified_msg = NULL, 
                  incorrect_msg = NULL) 

`test_function()` is probably the most comprehensive function of the entire `testwhat` package. In short, it allows you to test whether students correctly called particular functions, with the correct arguments and whether these arguments are correct. To assess all of these aspects, `test_function()` goes through the solution code to see which functions were called there and how, and also checks the solution environment to see what the value of the parameters is. This makes the comparison of function calls concise yet robust.

`name` should be the name of the function in quotes. `args` should be a vector of the function's arguments that you want to test. `index` becomes important if there are multiple calls of the same function that you want to test. `eval` controls whether or not to check the actual contents of the parameters that you pass or just their names. `eq_condition` specifies how to compare the parameters that you pass, similar to how `test_object()` uses this argument to compare objects. Finally, the `*_msg` arguments allow you to override the messages for different types of failures.

With `ignore` and `allow_extra` you can specify which arguments to ignore and allow when comparing student and solution code. For more information on this more advanced use, have a look at the in-package documentation.

### Example 1

Suppose you want the student to call the `round()` function on `pi` (a value that's available in R by default), as follows:

    *** =solution
    ```{r}
    # Round pi to three digits
    round(pi, 3)
    ```

The following SCT tests whether the `round()` function is used correctly:

    *** =sct
    ```{r}
    test_function("round", args = c("x", "digits"))
    success_msg("Nice job!")
    ```

To find out which arguments you have to specify in `args`, you can use `args(round)`. This will show that the names of the arguments of the `round()` function are `x` and `digits`. When a student submits his code and SCT is executed, `test_function()` tests whether the student has called the function `round()` and checks whether the values of the arguments are the same as in the solution. So in this case, it tests whether `round()` is used with the `x` argument equal to `pi` and the second argument equal to `3`. `test_function()` figures out the values of these arguments from the solution code and the solution environment that corresponds with it. The above SCT would accept all of the following submissions:

- `round(pi, 3)`
- `round(pi, digits = 3)`
- `round(x = pi, digits = 3)`
- `round(digits = 3, x = pi)`
- `round(pi, digits = 1 + 2)`
- `round(digits = 5 - 2, pi^2/pi)`

If you do not specify `args`, `test_function()` will simply check if `round()` was called.

#### Custom messages

In case of a failure, `test_function()` will automatically generate meaningful feedback that's specific to what the student did wrong, but you can also override these messages through:

- `not_called_msg`: in case the student did not call the function
- `args_not_specified_msg`: in case the student did not specify all arguments listed in `args`.
- `incorrect_msg`: in the case the student did not correctly specify all arguments listed in `args`.

If there are multiple arguments you're testing, you can also pass vectors of strings to `args_not_specified_msg` and `incorrect_msg`, so that the student is presented with a custom message that is specific to the argument that was not or incorrectly specified. This is not necessary, however.

Have a look at the same SCT as above, but this time with custom messages:

    *** =sct
    ```{r}
    test_fucntion("round", args = c("x", "digits"),
                  not_called_msg = "Have you used `round()` to round `pi`?",
                  args_not_specified = "Have you specified both the number to round and to how many digits this number should be rounded?",
                  incorrect_msg = c("Have you correctly specified that `round()` should round `pi`?",
                                    "Have you correctly set the `digits` argument to 3?"))
    success("Nice job!")
    ```

#### `eval`

With `eval`, you can control whether or not to check the values of the parameters that are passed to the function's arguments. If `eval = FALSE`, the actual names of the parameters are compared, not the value underlying them. `eval` can also be a logical vector, specifying for each argument whether its parameter should be evaluated or not.

If you change the SCT as follows (which in this example is not a good idea!):

    *** =sct
    ```{r}
    test_function("round", args = c("x", "digits"), 
                  eval = c(FALSE, TRUE))
    success("Nice job!")
    ```

not all of the student submissions listed above would be accepted, because now `pi` is checked literally, as the name `pi`, not as the number `3.1415...`. This means that `round(digits = 5 - 2, pi^2/pi)` wouldn't be accepted anymore. Using `eval = FALSE` becomes interesting when you're working with huge datasets and don't want to compare their values exhaustively, or when you're dealing with objects that depend on random elements, and thus can be different in student and solution environment.

### Example 2: Multiple function calls

`index`, which is 1 by default, becomes important when there are several calls of the same function. Suppose that your exercise requires the student to call the `round()` function twice: once on `pi` and once on `exp(1)`, Euler's number. A possible solution could be the following:

    *** =solution
    ```{r}
    # Call round on pi
    round(pi, 3)

    # Call round on e
    round(exp(1), 3)
    ```

To test both these function calls, you'll need the following SCT:

    *** =sct
    ```{r}
    test_function("round", index = 1)
    test_function("round", index = 2)
    success_msg("Two in a row, great!")
    ```

The first `test_function()` call, where `index = 1`, checks the solution code for the first function call of `round()`, finds it - `round(pi, 3)` - and then goes to look through the student code to find a function call of `round()` that matches the arguments. It is perfectly possible that there are 5 function calls of `round()` in the student's submission, and that only the fourth call matches the requirements for `test_function()`. As soon as a function call is found in the student code that passes all tests, `testwhat` heads over to the second `test_function()` call, where `index = 2`. The same thing happens: the second call of `round()` is found from the solution code, and a match is sought for in the student code. This time, however, the function call that was matched before is now 'blacklisted'; it is not possible that the same function call in the student code causes both `test_function()` calls to pass. 

This means that all of the following student submissions would be accepted:

  - `round(pi, 3); round(exp(1), 3)`
  - `round(exp(1), 3); round(pi, 3)`
  - `round(pi, 3); round(123.456); round(exp(1), 3)`
  - `round(exp(1), 3); round(123.456); round(pi, 3)`

Of course, you can also specify all other arguments to customize your test, such as `eval`, `args`, `not_called_msg` and `incorrect_msg`.

### Example 3: Advanced Automatic Feedback

The automatic messages that are generated when the student makes mistakes of different kinds is continuously improved to be as insightful as possible. For example, when the solution expects:

```
print(1.1234)
```

but the student submits:

```
print("1.1234")
```

An SCT that contains `test_function("print", args = "x")` will generate the message: "Have you correctly specified the argument `x` inside `print()`? You specified a character string, while it should be a number.". When comparing character strings between student and solution, this comparison goes further, hinting about potential incorrect capitalization, incorrect spacing, incorrect punctuation or possible typos.


