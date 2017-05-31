# Welcome to the CLArgs wiki!

It is possible to pass some values from the command line to your C programs when they are executed. These values are called command line arguments and many times they are important for your program especially when you want to control your program from outside instead of hard coding those values inside the code.

The command line arguments are handled using main() function arguments where argc refers to the number of arguments passed, and argv[] is a pointer array which points to each argument passed to the program. Following is a simple example which checks if there is any argument supplied from the command line and take action accordingly −

The java command-line argument is an argument i.e. passed at the time of running the java program.

The arguments passed from the console can be received in the java program and it can be used as an input.

So, it provides a convenient way to check the behavior of the program for the different values. You can pass N (1,2,3 and so on) numbers of arguments from the command prompt.

Simple example of command-line argument in java

**In this example**, we are receiving only one argument and printing it. To run this java program, you must pass at least one argument from the command prompt.


`class CommandLineExample{  `

`public static void main(String args[]){  `

  `System.out.println("Your first argument is: "+args[0]);  `

 `}  `

`}  `


**compile** by > javac CommandLineExample.java 
 
**run** by > java CommandLineExample sonoo  

**Output:** Your first argument is: sonoo


sources: [CLA](https://en.wikipedia.org/wiki/Command-line_interface)   |
        [C-CLA](https://www.tutorialspoint.com/cprogramming/c_command_line_arguments.htm)   |
        [JAVA-CLA](https://www.javatpoint.com/command-line-argument)   

