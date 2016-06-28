  	
    test_operator(name,
  	              index = 1,
  	              eval = TRUE,
  	              eq_condition = "equivalent",
  	              not_called_msg = NULL,
  	              incorrect_msg = NULL)

With `test_operator()` you can check whether the student correclty used inline operators. These inline operators include mathematical operators such as `+`, `-`, `*`, `%`, `%%`, and `^`, but also relational and logical operators: `>`, `<`, `<=`, `>=`, `==`, `!=`, `&`, `&&`, `|`, `||` and `!`.

The first argument, `name` should be the operator you want to check as a chararacter string. With `index`, you specify which operator that you specified in `name` in the solution code that should be matched. If `name = "+"` and `index = 2`, you want to compare the second `+` operation in the solution code with the student code. 

In any case, `test_operator()` will check if you called the operator often enough. If `eval = TRUE` (the default), the result of the inline operation will also be compared to the result that's generated in the solution environment. This means that how the operator was called doesn't really matter: as long as it's called and the results correspond. With `eq_condition` you can control how the student result and solution result should correspond. As usual, `not_called_msg` and `incorrect_msg` are custom messages to override the automatically generated feedback messages in case of different errors.

Similar to how `test_function()` works, `test_operator()` allows you to have operators in the wrong order, too many calls etc: `test_operator()` will keep looking for an operation that matches what's in the solution. Only if it hasn't found any call that meets all required conditions, a negative feedback message will be generated.

### Example 1

Suppose you want the student to calculate the sum of 8 and 12, as follows:

    *** =solution
    ```{r}
    8 + 12
    ```

A straightforward SCT to test this would be:

    *** =sct
    ```{r}
    test_operator("+")
    success_msg("Great job!")
    ```

All of the following submissions would be accepted:

    - `8 + 12`
    - `2 + 3; 8 + 12`
    - `8 + 12; 8 + 12`
    - `4 * 5; 7 * 3; a <- 8; a + 12`

