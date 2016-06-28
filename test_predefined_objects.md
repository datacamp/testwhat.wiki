
    test_predefined_objects(name, 
                            eq_condition = "equivalent",
                            eval = TRUE,
                            undefined_msg = NULL, 
                            incorrect_msg = NULL)

It will often happen that you prepare the student's workspace with several variables, going from objects such as character strings and single numbers to entire data frames. Typically, you'll specify these things in your pre exercise code or at the top of the sample code. Either way, you'll typically want to check the values of all these variables first, to see if the student didn't mess with them, before you head over to checking what the student actually had to do in the exercise.

`name` should be a vector of character strings, where each string is a variable name. The arguments `eq_condition` and `eval` are exactly the same as for `test_object()`. With `undefined_msg` and `incorrect_msg` you can override the default messages that are generated in case the student removed a variable or changed its contents. Note that these `*_msg` arguments can be vectors with the same length as the vector you specify in `name`: that way, you can create custom messages for different objects that had been modified.

### Example 1

Suppose that you have created the variables `a`, `b` and `c` in the pre exercise code, and you want the student to calculate the sum of all three and store them in a new variable `d`. The pre exercise code, sample code and solution code of such an exercise can look as follows:

    *** =pre_exercise_code
    ```{r}
    a <- 1
    b <- 2
    c <- 3
    ```

    *** =sample_code
    ```{r}
    # Calculate sum of a, b and c

    ```

    *** =solution
    ```
    # Calculate sum of a, b and c
    d <- a + b + c
    ```

To check if `a`, `b` and `c` still have the values that you assigned them in the pre exercise code, you can use the following SCT (also a `test_object()` call was included to actually check the correctness of `d`.)

    *** =sct
    ```{r}
    test_predefined_objects(c("a", "b", "c"))
    test_object("d")
    success_msg("Well done!")
    ```

### Under the hood

Basically, `test_predefined_objects()` is a wrapper around `test_object()`: for each variable name you specify, some meaningful defeault messages are generated after which `test_object()` is called. To learn more about how it works internally, feel free to check out the source code!
