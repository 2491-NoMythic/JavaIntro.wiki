Have you been noticing that the concepts we learned can carry over to Java? A lot of learning a different language after picking up another one is learning the syntax. We covered functions in Python too, and the concept of them is the same. It is a small block of code that we want to be able to call sometimes more than once. Sometimes they take arguments, or parameters, and sometimes they return a value. Lets look at a simple function in Java.

```
package examples.d_function;

public class Function {
    public static void printHello() {
        System.out.println("Hello");
    }

    public static void printStuff(String stuff) {
        System.out.println(stuff);
    }

    public static void main(String[] args) throws Exception {
        printHello();
        printStuff("Hello World");
        printStuff("Programming is cool");
    }
}
```

For now, when we call our functions directly from main, which is static, we need to call our functions static too.

Here we have 2 functions. The first function doesn't have any parameters, and it doesn't return anything. Another way to say noithing, is a void. We didn't have to tell Python if we returned something or not, but Java wants to know if we do. We will look more at returning stuff in a minute.

Just like in Python we can call functions with different parameters. In the printStuff function we print to the console the string we pass to the function.

Can you change the code to print your message 5 times? Are there 2 different places you could put your loop? Why would you choose the different places?

Can you change the code to accept a name, such as "Sarah", and then print "Hello Sarah"? 
Hint: println prints a whole line, print doesn't drop to the next line.

Now lets take a bit more of a look at [strings](Strings).
 