## Randomness

To check the correctness of function calls, R objects etc. `testwhat` uses a student and solution environment. The pre exercise code (PEC) and student submission are executed in the student environment. Likewise, the PEC and the solution code are executed in the solution envrionment.

For basic exercises that don't involve a random componenent, this works fine. As soon as your R code depends on pseudo-random numbers, however, this could imply a mismatch between objects in the student and solution code. To solve this, the R backend specifies seeds itself. (see `?set.seed` for more background)

Before running the PEC in the student environment, the backend specifies a random seed based on the current time in seconds (i.e. a random seed). Before running the PEC in the solution environment, the same seed is reset. That way, the PEC leads to the exact same student and solution environments, even when randomly generated numbers are used. As an example, the following PEC will lead to the same `my_samples` object in both student and solution environment.

	*** =pre_exercise_code
	```{r}
	my_samples <- rnorm(100)
	```

If you want to work with your own seed in the PEC, simply use `set.seed()` at the top of your script, which overrides the seed the backend specified:

	*** =pre_exercise_code
	```{r}
	set.seed(123)
	my_samples <- rnorm(100)
	```

On exercise startup, the backend will run the solution code after running the PEC in the solution environment. Before the backend runs the solution code, however, a _script seed_ will be specified with `set.seed()`. This random seed is again based on the current time. This same seed will be used to reset the seed before each submission of a student: that way, there will again be perfect correspondence between both environments. If you want to work with a custom script seed, you have two options. You can either place a `set.seed()` call at the top of both the sample and solution code and tell the student to not touch this. This is clearly non-ideal, so there's a second option: the backend provides the function `custom_seed()`. Just like `set.seed()` it takes a number that is used as the seed. If you call this function in your pre exercise code, the backend will use this seed instead of its own randomly generated seed before executing the solution code in the solution environment and before executing the student submission in the student environment.

	*** =pre_exercise_code
	```{r}
	custom_seed(1234)
	```

**In general, using `set.seed()` and `custom_seed()` in your exercises is not necessary to ensure correspondence between your student and solution environment: the backend takes care of this for you. These functions are only necessary if you want to manually set a seed for either the pre exercise code or the student/solution code**