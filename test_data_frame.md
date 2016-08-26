
    test_data_frame(name,
                    columns = NULL,
                    eq_condition = "equivalent",
                    undefined_msg = NULL,
                    undefined_cols_msg = NULL,
                    incorrect_msg = NULL)

Because R deals very often with data frames, `testwhat` features a `test_data_frame()` function that's basically a more specialized version of `test_object()`. The function allows you to test the existence and correctness of particular data frame columns, that you specify through the `columns` argument.


### Example 1

Suppose that you prepare a data frame and expect the student to add an extra column to this data frame, that is the sum of the columns `count1` and `count2`. The sample code and solution of this exercise could look as follows:

    *** =sample_code
    ```{r}
    # A dataframe df is available
    df <- data.frame(name = c("vincent", "lisa", "robin"),
                     count1 = c(4, 7, 2),
                     count2 = c(5, 8, 10))

    # Add a column tot, sum of count1 and count2

    ```

    *** =solution
    ```{r}
    # A dataframe df is available
    df <- data.frame(name = c("vincent", "lisa", "robin"),
                     count1 = c(4, 7, 2),
                     count2 = c(5, 8, 10))

    # Add a column tot, sum of count1 and count2
    df$tot <- df$count1 + df$count2
    ```

To check whether the student correctly added this column, you can use the following SCT. As usual, the function is able to produce meaningful feedback in case of failure, but these messages can be overridden. To explain the meaning of the different messages, we went ahead and specified custom messages for each one of them:

    *** =sct
    ```{r}
    test_data_frame("df", columns = "tot",
                    undefined_msg = "Make sure to not remove `df`!",
                    undefined_cols_msg = "Have you added the column `tot` to `df`?",
                    incorrect_msg = "Have you correctly calculated the column `tot` based on `count1` and `count2`?")
    ```

The SCT with `check_*()` functions would look as follows:

    *** =sct
    ```{r}
    ex() %>% check_object("df", undefined_msg = "Make sure to not remove `df`!") %>%
      check_column("tot", col_missing_msg = "Have you added the column `tot` to `df`?") %>%
      check_equal(incorrect_msg = "Have you correctly calculated the column `tot` based on `count1` and `count2`?")
    ```

