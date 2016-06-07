`test_mc` is used to provide tailored feedback in Multiple Choice Exercises.

Below is the code for a multiple choice exercise example, with an SCT that uses `test_mc()`:

    --- type:MultipleChoiceExercise lang:r xp:50 skills:1
    ## Who wrote R?
    
    Who was NOT one of the originators of the R programming language?
    
    *** =instructions
    - Robert Gentleman
    - Ronald McDonald
    - Ross Ihaka
    
    *** =hint
    Here's a hint: burgers.
    
    *** =sct
    ```{r,eval=FALSE}
    test_mc(correct = 2, 
            feedback_msgs = c("Incorrect. Robert did conceive R.",
                              "Correct! R wasn't developed by a clown.",
                              "Incorrect. Ross is one of the originators."))
    ```

The first argument of `test_mc()`, `correct`, should be the number of the correct answer in the list. In this case, the second answer is correct, as Ronald McDonald is not an originator of R, so `correct = 2`. The `feedback_msgs` argument should be a vector of strings with a length equal to the number of possible options. This argument is optional as well, but the default messages are very general. It is encouraged to provide feedback messages that are more informative and tailored to the content. Make sure to correctly order the feedback message such that it corresponds to the possible answers that are listed in the instructions tab. Notice here that you have to specify the success message together with the feedback message in case of an incorrect option, so there is not need to additionally use `success_msg()` here.