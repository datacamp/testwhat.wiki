
    test_if_else(index = 1,
                 if_cond_test = NULL,
                 if_expr_test = NULL,
                 else_expr_test = NULL,
                 not_found_msg = NULL,
                 missing_else_msg = NULL)

`test_if_else()` enables you to test the correctness of if-else statements in a student's submission. For each part of an `if else` construct, you can specify a sub-SCT that checks these parts. That way, the sub-SCTs are 'localized', as they only consider a part of the student's submission.

### Example 1

Suppose an exercise asks the student to write an if-else statement that checks whether a variable `x` is `TRUE`. If so, it should print `"x is TRUE!"`. Else, it should print, `"x is not TRUE!"`. The solution could look something like this:

	*** =solution
	```{r}
	# Predefined value of x
	x <- TRUE

	# Code the if else construct
	if (x) {
	  print("x is TRUE!")
	} else {
	  print("x is not TRUE!")
	}
	```

	*** =sct
	```{r}
	test_object("x") # to check whether x was correctly defined
  test_if_else(if_cond_test = test_student_typed("x"),
               if_expr_test = test_function("print", "x"),
               else_expr_test = test_function("print", "x"))
  success_msg("Great job!")
	```

The `test_if_else()` function parses the if-else statement, and sees if it structure corresponds with the if-else statement that is found in the solution: for example, if there's an else statement in the solution, there should also be one in the student's submission.

Next, it chops up the if-else statement into its composing parts: the if condition, the if expression and the else expression. For each of these parts, you can specify a sub-SCT, that is run on this small element of the student's submission. For example, in the tests you specify in the `if_expr_test` part, `testwhat` only considers the code that was found in the expression part of the `if` test. In the case of the solution shown above, that corresponds to `print("x is TRUE!")`. `test_function("print", "x")`, the sub-SCT that's specified for this part, thus only checks whether `print()` was called inside this part of the submission. The same thing holds for `if_cond_test` and `else_expr_test`.

`index` becomes important when you want to test the correctness of different if else constructs in the same submission. `index = 2`, for example, will select the second if-else construct from both the student and solution code and take the same steps as highlighted above:

With `not_found_msg` you can override the automatically generated message that is presented in case no if else statement or not enough if-else statements were found. With `missing_else_msg` you can override the message that is presented when no else part is found.

Note: the `check_*()` equivalent of this SCT:

  *** =sct
  ```{r}
  ex() %>% check_object("x")
  ifelse <- ex() %>% check_if_else()
  ifelse %>% check_cond() %>% check_code("x")
  ifelse %>% check_if() %>% check_function("print") %>% check_arg("x") %>% check_equal()
  ifelse %>% check_else() %>% check_function("print") %>% check_arg("x") %>% check_equal()
  ```

### if, else if, else

It is also possible to use `else if` in R. How to test this? Well, behind the scenes, R parses the following structure:

    if (condition1) {
      expression
    } else if (condition2) {
      expression
    } else {
      expression
    }

as if it follows this structure:

    if (condition1) {
      expression
    } else {
      if (condition2) {

      } else {

      }
    }

If you want to test such a piece of code, you therefore need a `test_if_else()` call inside the `else_expr_test` argument of your top-level `test_if_else` call.

### Caution

You can use all functions inside the sub-SCTs of `test_if_else()`, but not all of them might work as you'd expect. Remember that functions like `test_object()` and `test_function()` often depend on both the student and solution environment. It is possible that during execution of control flow these values change. The `testwhat` functions will always compare the 'end environment' of student and solution, it is not possible to do matching on intermediate values of objects that are changed further in the script.
