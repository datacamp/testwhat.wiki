
    test_while_loop(index = 1,
                    cond_test = NULL,
                    expr_test = NULL,
                    not_found_msg = NULL)

As the name suggests, you can use `test_while_loop()` to test if a while loop was properly coded. Similar to how `test_if_else()` and `test_for_loop()` works, `test_while_loop()` parses the while loop in the student's submission and breaks it up into its composing parts. Next, it compares these parts with the corresponding parts in the for loop of the solution code. It does this through sub-SCTs that you specify in `cond_test` and `expr_test`.

`test_while_loop()` works in almost the exact same way as `test_for_loop()`. [Have a look at the wiki article of `test_for_loop()` for an example](https://github.com/datacamp/testwhat/wiki/test_for_loop).