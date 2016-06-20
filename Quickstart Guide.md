## Quickstart Guide

To start teaching on DataCamp, you should go to https://www.datacamp.com/teach. With the [Getting Started documentation there](https://www.datacamp.com/teach/documentation#tab_getting_started) you'll be up and running in no time.

Basically, you have to log in to DataCamp, link your account to GitHub, and then create a new GitHub repository. The DataCamp Teach application uses GitHub to host your course files; whenever you make a change to the course files in the GitHub repository, the corresponding DataCamp course is updated for you.

If you've used DataCamp Teach to set up a template R course for you, you'll find a file called `chapter1.Rmd` in the resulting GitHub repository. It's in these chapter files that exercises for the first chapter are coded up. There's the exercise header, that tells the type, xp and skills of the exercises, but also parts that specify the exercise contents, instructions, a hint and code blocks: the pre exercise code, sample and solution code, and finally, the SCT, short for Submission Correctness tests. To learn more about these different components of a DataCamp exercise, visit the [Code Exercises Article](https://www.datacamp.com/teach/documentation#tab_code_exercises) of the DataCamp Teach documentation. Here, we'll focus just on the SCT.

### Example: Calculate the mean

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

