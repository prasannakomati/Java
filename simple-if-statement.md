# Java – Simple If Statement

## 1. What is an If Statement?

An **If Statement** is a decision-making statement in Java.

It is used to execute a block of code only when a given condition is `true`.

If the condition is `false`, the block of code will be skipped.

## 2. Real-Time Example 🌧️

Let's assume you are going to college.

- If it is raining, you take an umbrella.
- If it is not raining, you don't need to take an umbrella.

Here, you are making a decision based on a condition.

Similarly, Java uses an If Statement to make decisions.

## 3. Syntax

```java
if (condition)
{
    // Code to execute
}
```

### Explanation

- `if` – Keyword used to check a condition.
- `condition` – A Boolean expression that returns true or false.
- `{ }` – Defines the block of code.
- If the condition is true, the code inside the block executes.
- If the condition is false, the block is skipped.

## 4. Java Program

```java
public class SimpleIf
{
    public static void main(String[] args)
    {
        boolean isRaining = true;

        if (isRaining == true)
        {
            System.out.println("Take an Umbrella");
        }
    }
}
```

## 5. Output

```text
Take an Umbrella
```

## 6. How Does It Work?

**Step 1:** A Boolean variable `isRaining` is declared and initialized with `true`.

**Step 2:** The If Statement checks the condition:

```java
isRaining == true
```

**Step 3:** Since the condition is true, the code inside the If block executes.

**Step 4:** The following message is printed:

```text
Take an Umbrella
```

## 7. What Happens If the Condition Is False?

If we change the variable value:

```java
boolean isRaining = false;
```

Now the condition becomes false.

So, Java skips the code inside the If block.

**Note:** No output will be displayed.

## 8. Flowchart

```text
       START
         |
         v
  Check Condition
         |
         v
     Is True?
      /    \
    Yes     No
     |       |
     v       |
 Execute     |
 Code        |
     |       |
     v       v
       END
```

## 9. Key Points ⭐

1. If Statement is a decision-making statement.
2. It checks a condition.
3. The condition must return a Boolean value (`true` or `false`).
4. If the condition is true, the code executes.
5. If the condition is false, the code is skipped.
6. The Else block is not required in a Simple If Statement.

## 10. Conclusion

The Simple If Statement in Java is used to execute a block of code based on a condition.

**Remember:** True → Execute | False → Skip.
