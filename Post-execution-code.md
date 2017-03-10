In some cases, you want to execute code _after_ running the SCT.

Say you expect the user to type the following:

```R
x <- 5
```

But next time they run the piece of code (if they made a mistake, for example), you don't want `x` to be available in the workspace. You can write the SCT as follows:

```R
tryCatch({
  ex() %>% check_object('x')
}, finally = {
  execute_student(rm(x))
})
```

The `finally` block in `tryCatch()` makes sure that `rm(x)` is always executed, in the student environment (global environment). You can use `execute_student()` to execute code in the student environment, and `execute_solution()` to execute code in the solution environment.

**Warning:** When an exercise initializes, the solution is executed in the solution environment. If the student makes a mistake, the pre exercise code is run again in the student environment, but the solution environment is not built up again. If you change the solution environment in the `finally` block; the change will still be there the next time the student submits his/her code.
