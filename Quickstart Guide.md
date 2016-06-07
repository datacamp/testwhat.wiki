To start teaching on DataCamp, you should go to https://www.datacamp.com/teach. With the [Getting Started documentation there](https://www.datacamp.com/teach/documentation#tab_getting_started) you'll be up and running in no time.

Basically, you have to log in to DataCamp, link your account to GitHub, and then create a new GitHub repository. The DataCamp Teach application uses GitHub to host your course files; whenever you make a change to the course files in the GitHub repository, the corresponding DataCamp course is updated for you.

If you've used DataCamp Teach to set up a template R course for you, you'll find a file called `chapter1.Rmd` in the resulting GitHub repository. It's in these chapter files that exercises for the first chapter are coded up. There's the exercise header, that tells the type, xp and skills of the exercises, but also parts that specify the exercise contents, instructions, a hint and code blocks: the pre exercise code, sample and solution code, and finally, the SCT, short for Submission Correctness tests. To learn more about these different components of a DataCamp exercise, visit the [Code Exercises Article](https://www.datacamp.com/teach/documentation#tab_code_exercises) of the DataCamp Teach documentation. Here, we'll focus just on the SCT.

### Example 1: Calculate the mean

Suppose the exercise asks the student to calculate the mean of all single-digit numbers and to assign this result to `m`. This result should also be printed to the console. In your `chapter1.md` file, this exercise could look something like this (if you add this exercise to your own chapter file in your GitHub repo that's linked to DataCamp, the exercise will automatically be added to your course):

		--- type:NormalExercise lang:r xp:100 skills:1
		## Calculate the mean

		In this exercise, you'll be calculating a mean.

		*** =instructions
		- Create a variable `m`, equal to the mean of the numbers 0 up to 9.
		- Print out `m`.

		*** =hint
		- You can use `mean(0:9)` to calculate `m`.
		- To print out a variable, simply write the variable name on a new line.

		*** =pre_exercise_code
		```{r}
		# no pre exercise code required
		```

		*** =sample_code
		```{r}
		# Calculate the mean of all single digit numbers and assign the result to 'm'
		

		# print the result to the console
		
		```

		*** =solution
		```{r}
		# Calculate the mean of all single digit numbers and assign the result to 'm'
		m <- mean(0:9)

		# print the result to the console
		m
		```

		*** =sct
		```{r}
		test_function("mean", args = "x")
		test_object("m")
		test_output_contains("m")
		test_error()
		success_msg("Great job!")
		```

The SCT uses five `pythonwhat` functions to test the correctness of the student's submission. 

- `test_function()` tests whether the student has called the function `mean()` with the argument `x`. `testwhat` parses the entire student submission to see whether the functions were called in a similar fashion. The actual value of the arguments is checked: `mean(c(0,1,2:7,8,9))` would also be accepted, for example.
- `test_object()` here tests whether the resulting object `m` is defined by the student, and whether its value corresponds to the value `m` in the solution environment.
- `test_output_contains()` checks whether the output that is generated when evaluating the expression `m`, is available in the output the student generated with his or her submission.
- `test_error()` checks whether the student's submission generated an error. 
- Finally, `success_msg()` specifies the success message that is presented to the student if he or she solved the exercise correctly.

There are still some things that can be done better here. Say, for example, that the student chose to calculate the mean with a combination of `sum()` and `length()`, like this:

    vec <- 0:9
    m <- sum(vec)/length(vec)
    m

This should be accepted as well. Only when the object wasn't correct, should the SCT see if the function `mean()` was used, to help the student. This subtlety can be added with `test_correct()`:

    ```{r}
    test_correct({
      test_object("m")
    }, {
      test_function("mean", args = "x")	
    })
    
    test_output_contains("m")
    test_error()
    success_msg("Great job!")
    ```

This code first checks whether the object was correctly defined. If yes, `test_function()` is ignored and the checker goes over to `test_output_contains()`. If not, `test_function()` is run to see what's wrong. It's possible that all of the tests in the second chunk of `test_correct()` pass, although the tests in the first chunk didn't pass. To make sure that a fail happens in this case, the first chunk is run again after the second chunk.

Notice here, that not a single feedback message was specified manually. `testwhat` generated automated feedback messages. The SCT remains crisp and very readable this way. However, it's possible to override this default feedback messages with custom ones. To customize the `test_output_contains()` function, for example, you can use the SCT below. Notice how you can use Markdown syntax inside the messages: `testwhat` interprets the strings as markdown and converts them to HTML to be shown appropriately in the browser.

    ```{r}
    test_correct({
      test_object("m")
    }, {
      test_function("mean", args = "x")	
    })

    test_output_contains("m", incorrect_msg = "Don't forget to print the value of `m` to the console.")
    test_error()
    success_msg("Great job!")
    ```

### Example 2: Function definition

Suppose you want the student to define a function, `my_fun()`, that calculates the sum of the absolute values of the input vector. This function should then be called on the number 3 and -5 and stored in a variable `out`. This is a possible implementation of such an exercise:

		--- type:NormalExercise lang:r xp:100 skills:1
		## Create your own function

		In this exercise, you'll be creating your own function.

		*** =instructions
		- Create the function `my_fun`, that takes two arguments. It returns the sum of the absolute values of these input arguments.
		- Call `my_fun` with the arguments 3 and -5 and store the result in `out`

		*** =hint
		- To create the function `my_fun`, use `my_fun <- function(a, b) { }`. Can you fill in the body?
		- `my_fun(2, 4)` is a possible way to call `my_fun`.

		*** =pre_exercise_code
		```{r}
		# no pre exercise code required
		```

		*** =sample_code
		```{r}
		# Define my_fun
		

		# Create the variable out
		
		```

		*** =solution
		```{r}
		# Define my_fun
		my_fun <- function(a,b) {
			abs(a) + abs(b)
		}

		# Create the variable out
		out <- my_fun(3, -5)
		```

		*** =sct
		```{r}
		test_function_definition("my_fun",
		                         function_test = {
		                           test_expression_result("my_fun(1,2)")
		                           test_expression_result("my_fun(-1,2)")
		                           test_expression_result("my_fun(1,-2)")
		                           test_expression_result("my_fun(-1,-2)")
		                         },
		                         body_test = {
		                           	test_function("abs")
		                         })
		test_correct({
		  test_object("result")
		}, {
		  test_function("my_fun")
		})
		success_msg("Nice one! Notice how the result of `my_fun()` will always be positive.")
		```

- `test_function_definition()` does several things:
  + First, it checks whether `my_fun()` was defined by the student.
  + Next, it checks whether calling `my_fun(1,2)` inside the student environment gives the same result as calling `my_fun(1,2)` in the solution environment. This is a robust way of checking the function definition, as it makes abstraction of function arguments and underlying implementation of the function. It does the same for the other calls of `my_fun()`.
  + If some of the tests defined in `function_test` fail, the tests in `body_test` are run (this function used `test_correct()` under the hood). The body test is executed as if the body of the function was the only code in the student submission. If, for example, the student used `abs()` outside the function definition, this would be ignored. Notice here that no arguments are specified. This would make `test_function()` to compare the actual values of the arguments. This is information that is not available, as `a` and `b` are not variables that are defined in the workspace. Also notice that `test_function()` is able to test whether `abs()` was called twice. It infers this from the solution and checks whether the student did the same number of calls.
- Again, the construct of `test_correct()` in combination with `test_object()` and `test_function()` is used. Again, no arguments are specified in `test_function()`, as the exercise did not specify the names of the arguments to use. This call thus only tests if `my_fun()` was called, not if it was called with the correct inputs.

### Example 3: if else construct

Suppose an exercise asks the student to write an if test that checks whether a variable `x` is `TRUE`. If so, it should print `"x is TRUE!"`. Else, it should print, `"x is not TRUE!"`. Have a look at a possible implementation of such an exercise:

		--- type:NormalExercise lang:r xp:100 skills:1
		## Write some control flow

		In this exercise, you'll be writing an `if` `else` construct.

		*** =instructions
		Finish the `if` `else` construct, so that:
		- `"x is TRUE!"` is printed out when `x` is `TRUE`.
		- `"x is not TRUE!"` if this is not the case.

		*** =hint
		- You can simply use `if (x)` in the beginning of your construct.
		- To print out values inside an `if` `else` construct, use `print()`.

		*** =pre_exercise_code
		```{r}
		# no pre exercise code required
		```

		*** =sample_code
		```{r}
		# Predefined value of x
		x <- TRUE

		# Finish the if else construct
		if ___ {
		  ___
		} else {
		  ___
		}
		```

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

The `test_if_else()` function parses the if-else statement and allows you to write test blocks for each part specifically. For example, in the tests you specify in the `if_cond_test` part, `testwhat` only considers that code that was found in the `condition` part of the `if` test, i.e. `x` in the case of the solution. `test_student_typed("x")` thus only checks whether `x` was typed inside the condition of the `if` test. The same thing holds for `if_expr_test` and `else_expr_test`.

For testing `for` and `while` loops, you can use `test_for_loop()` and `test_while_loop()` in a similar way.