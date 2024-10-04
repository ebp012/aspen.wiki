The repeat loop repeats an action a certain number of times. It is an alternative to the [while loop](https://github.com/ebp012/Aspen/wiki/while) that can be used when the number of repetitions is known. Here is an example of code:
```
note("Sample program to count up to 20: \n");
$a = 0;
repeat (20) {
    print(a=a+1)
};
print("Done");
```
The above code will print the numbers 1 through 20, and print out "Done" at the very end.

The number of repetitions can also be a variable, as shown below:
```
note("Sample program to count up to 20: \n");
$i = 20;
$a = 0;
repeat(i){print(a=a+1)};
print("Done");
```
This code will perform the same function. However, it's best practice not to declare unnecessary variables in order to keep one's code clean.