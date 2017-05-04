# testwhat?

A major part of DataCamp's interactive learning is centered around automated and meaningful feedback. When a student submits an incorrect answer, the system tells the student what he or she is doing wrong. This happens through so-called submission correctness tests, or SCTs. An SCT is a test script that compares the different steps in a student's submission to the ideal solution, and generates meaningful feedback along the way.

`testwhat` is an R package that can help you write these SCTs for interactive R exercises on DataCamp. It allows you to easily compare parts in the student's submission with the solution code. The `testwhat` package is a wrapper around [Hadley Wickham's `testthat` package](https://github.com/hadley/testthat), the standard of unit testing in R. `testwhat` provides a bunch of functions to test object definitions, function calls, function definitions, for loops, while loops, and many more. You can also use `testwhat` to write custom unit tests. `testwhat` automatically generates meaningful feedback that's specific to the student's mistake; you can also choose to override this feedback with custom messages.

**[See interactive SCT examples here](https://datacamp.github.io/courses-testwhat-tutorial/testing-objects.html)**

Writing SCTs, for which `testwhat` is built, is only one part of creating DataCamp exercises. For general documentation on creating R courses on DataCamp, visit the [Teach Documentation](https://www.datacamp.com/teach). To write SCTs for Python exercises on DataCamp, have a look at [pythonwhat](https://github.com/datacamp/pythonwhat).

# How does it work?

When a student starts an exercise on DataCamp, an R session is started and the `pre_exercise_code` (PEC) is run. This code, that the author specifies, initializes the R workspace with data, loads relevant packages etc., such that students can start coding the essence of the topics treated. Next, a separate solution environment is created, in which the same PEC and actual solution code, also coded by the author, is executed.

When a student submits an answer, his or her submission is executed and the output is shown in the R Console. Then, the correctness of the submission is checked by executing the Submission Correctness Test, or SCT. Basically, your SCT is an R script with calls to `testwhat` test functions. `testwhat` features a variety of functions to test a user's submission in different ways; examples are `test_object()`, `test_function()` and `test_output_contains()`. To do this properly, `testwhat` uses several resources:

- The student submission as text, to e.g. figure out which functions have been called.
- The solution code as text, to e.g. figure out whether the student called a particular function in the same way as it is called in the solution.
- The student environment, to e.g. figure out whether a certain object was created.
- The solution environment, to e.g. figure out whether an object that the student created corresponds to the object that was created by the solution.
- The output that's generated when executing the student code, to e.g. figure out if the student printed out something.

If, during execution of the SCT, a test function notices a mistake, an appropriate feedback will be generated and presented to the student. It is always possible to override these feedback messages with your own messages. Defining custom feedback will make your SCTs longer and they may be error prone (typos, etc.), but they typically give the exercise a more natural and personalized feel.

If all test functions pass, a success message is presented to the student. `testwhat` has some messages in store from which it can choose randomly, but you can override this with the `success_msg()` function.

## Behind the scenes

`testwhat` features a bunch of functions to test a user's submission in different ways. Some of these functions have a lot in common. There is `test_function()` and `test_function_result()` for example; the first checks if a function was called with the correct arguments, while the second one checks whether the result of calling the function again is correct. Both these functions first have to check whether the function that's being tested is called in the first place.

To reduce code duplication, the underlying implementation has recently been updated to use a bunch of `check_*()` functions. You can think of these `check_*()` functions as more atomic tests. As an example, the following call:

```R
test_function("mean", args = "x",
              not_called_msg = "Make sure to call `mean()`",
              args_not_specified_msg = "Have you specified the argument `x`?",
              incorrect_msg = "Have you correctly specified the argument `x`?")
```

Is equivalent to the following command (we're conveniently using [`magrittr`'s pipe operator](https://cran.r-project.org/web/packages/magrittr/vignettes/magrittr.html) here):

```R
ex() %>%
  check_function("mean", not_called_msg = "Make sure to call `mean()`") %>%
  check_arg("x", arg_not_specified_msg = "Have you specified the argument `x`"?) %>%
  check_equal(incorrect_msg = "Have you correctly specified the argument `x`?")
```

As you can see, this second, more 'granular' version is more verbose, but it is also very explicit about what you're testing and what the feedback should be for every test. Every `check_*()` tests a single thing. Also, because of the granularity and the underlying architecture, it's easier to write complex SCTs for which no `test_*()` functions exist.

The architecture consists of building 'exercise states', containing all the resources listed in [the previous section](https://www.github.com/datacamp/testwhat/wiki#how-does-it-work). This state can be decorated with more details, such as function calls, expressions, sub-states (for testing control structures) etc.

# Overview

To get started, make sure to check out the [Quickstart Guide](https://www.github.com/datacamp/testwhat/wiki/Quickstart_Guide).

This wiki also goes over every test function that `testwhat` features, explaining all arguments and covering different use cases. They will give you an idea of how, why and when to use them.

_NOTE_: at the end of each article, you will find some examples of the tests in a 'granular' version, using `check_*()` functions, as explained [above](https://github.com/datacamp/testwhat/wiki#behind-the-scenes).

**Basic functions**

- Multiple choice exercises: [test_mc()](https://github.com/datacamp/testwhat/wiki/test_mc)
- What student typed: [test_student_typed()](https://github.com/datacamp/testwhat/wiki/test_student_typed)
- Which output is generated: [test_output_contains()](https://github.com/datacamp/testwhat/wiki/test_output_contains)
- Value of object in ending scope: [test_object()](https://github.com/datacamp/testwhat/wiki/test_object)
- Check if objects haven't changed: [test_predefined_objects()](https://github.com/datacamp/testwhat/wiki/test_predefined_objects)
- Usage of function: [test_function()](https://github.com/datacamp/testwhat/wiki/test_function)
- Result of function: [test_function_result()](https://github.com/datacamp/testwhat/wiki/test_function_result)
- Usage of operators: [test_operator()](https://github.com/datacamp/testwhat/wiki/test_operator)
- No errors: [test_error()](https://github.com/datacamp/testwhat/test_error)

**Logic-inducing functions**

- If some tests fail, do other tests to pinpoint the problem: [test_correct()](https://www.github.com/datacamp/testwhat/wiki/test_correct)
- Specify several tests, only one of which should pass: [test_or()](https://www.github.com/datacamp/testwhat/wiki/test_or)

**Advanced functions**

- Value of data frame in ending scope: [test_data_frame()](https://github.com/datacamp/testwhat/wiki/test_data_frame)
- If ... else ... constructs: [test_if_else()](https://github.com/datacamp/testwhat/wiki/test_if_else)
- For loops: [test_for_loop()](https://github.com/datacamp/testwhat/wiki/test_for_loop)
- While loops: [test_while_loop()](https://github.com/datacamp/testwhat/wiki/test_while_loop)
- Test user-defined functions: [test_function_definition()](https://github.com/datacamp/testwhat/wiki/test_function_definition)

**Advanced topics**

- [Randomness](https://github.com/datacamp/testwhat/wiki/Randomness)
- [allow_solution_error()](https://github.com/datacamp/testwhat/wiki/allow_solution_error)
- [Block solution execution](https://github.com/datacamp/testwhat/wiki/Block-Solution-Execution)
- [Post execution code](https://github.com/datacamp/testwhat/wiki/Post-execution-code)

All these functions are also documented inside the `testwhat` source code itself. Follow the instructions in the [README](https://github.com/datacamp/testwhat) to install and load the package. Next, you can use `?function_name` to read through its documentation.

For more full examples of SCTs for R exercises on DataCamp, check out the [source files of the introduction to R course](http://www.github.com/datacamp/courses-intro-to-r). In the chapter files there, you can can see the SCTs that have been written for several exercises.

To test your understanding of writing SCTs for R exercises on the DataCamp platform, you can take the course [Writing SCTs with testwhat](https://www.datacamp.com/courses/writing-scts-with-testwhat) course.

After reading through this documentation, we hope writing SCTs for R exercises on DataCamp becomes a painless experience. If this is not the case and you think improvements to `testwhat` and this documentation are possible, [please let us know](mailto:content-engineering@datacamp.com)!
