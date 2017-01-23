
		function (check_code, diagnose_code) 

`test_correct()` allows you to add logic to your SCT. Normally, your SCT is simply a script with subsequent `testwhat` function calls, all of which have to pass. `test_correct()` allows you to bypass this: you can specify a "sub-SCT" in the `check_code` part, that should pass. If these tests pass, the "sub-SCT" in `diagnose_code` is not executed. If the tests don't pass, the "sub-SCT" in `diagnose_code` is run, typically to dive deeper into what the error might be and give more specific feedback.

To accomplish this, the "sub-SCT" in `check_code` is executed silently, so that failure will not cause the SCT to stop and generate a feedback message. If the execution passes, all is good and `test_correct()` is abandoned. If it fails, `diagnose_code` is executed, not silently. If the `diagnose_code` part fails, the feedback message that it generates is presented to the student. If it passes, the `check` part is executed again, this time not silently, to make sure that a `test_correct()` that contains a failing `check` part leads to a failing SCT.

### Example 1

As an example, suppose you want the student to calculate the mean of a vector `vec` and store it in `res`. A possible solution could be:

    *** =solution
    ```{r}
    # vec is predefined for you
    vec <- c(1, 2, 3, 4, 5, 6)

    # Calculate result
    result <- mean(vec)
    ```

You want the SCT to pass when the student manages to store the correct value in the object `result`. How `result` was calculated, does not matter to you: as long as `result` is correct, the SCT should accept the submission. If something `result` is not correct, you want to dig a little deeper and see if the student used the `mean()` function correctly. The following SCT will do just that:

    *** =sct
    ```{r}
    test_correct(test_object("result"),
                 {
                    test_function("mean", args = "x")
                    test_error()
                  })
    ```

Notice that it's perfectly possible to specify more than one SCT function call in the arguments: just wrap the different calls in curly braces. This is so easy thanks to R's functional programming features.

Let's go over what happens when the student submits different versions of the fifth line of code in the solution:

- The student submits `result <- mean(vec)`, so exactly the same code as the solution. `test_correct()` executes the first sub-SCT, `test_object("result")`. This test passes, so `test_correct()` is exited and `test_function()` and `test_correct()` are not executed. The SCT passes.
- The student submits `result <- sum(vec)/length(vec)`, which also leads to the correct value in `result`. `test_correct()` executes the first sub-SCT, `test_object("result")`. This test passes, so `test_correct()` is exited and `test_function()` is not executed. So the entire SCT passes even though `mean()` was not used.
- The student submits `result <- mean(vec + 1)`. `test_correct()` executes the first sub-SCT, `test_object("result")`. This sub-SCT fails, so `test_correct()` heads over to the second, 'diagnose' sub-SCT and executes the `test_function("mean", args = "x")` and `test_error()` functions one after the other. `test_function()` will fail, because the parameter passed to `mean()` does not correspond to the argument passed in the solution. A meaningful, specific feedback message is presented to the student: you did not correctly specify the argument inside `mean()`.
- The student submits `result <- mean(vec) + 1`. `test_correct()` executes the first sub-SCT, `test_object("result")`. This test fails, so `test_correct()`  heads over to the second, 'diagnose' sub-SCT and executes the `test_function("mean", args = "x")` and `test_error()` functions one after the other. Both of these functions pass, because `mean()` is called in exactly the same way in the student code as in the solution. Because there is something wrong - `result` is not correct - the 'check' sub-SCT, `test_object("result")` is executed again, and this time its feedback on failure is presented to the student. The student gets the message that `result` does not contain the correct value.

### Why to use `test_correct()`

You will find that `test_correct()` is an extremely powerful function to allow for different ways of solving the same problem. You can use `test_correct()` to check the end result of a calculation. If the end result is correct, you can go ahead and accept the entire exercise. If the end result is incorrect, you can use the `diagnose_code` part of `test_correct()` to dig a little deeper. 

It is also perfectly possible to use `test_correct()` inside another `test_correct()`, to make things more advanced. Just make sure to not mess up the parentheses and curly brackets in this case; it can become pretty messy!