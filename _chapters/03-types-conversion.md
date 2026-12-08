---
title: "Data Types and Type Conversion"
teaching: 20
exercises: 20
questions:
- "What kinds of data do programs store?"
- "How can I convert one type to another?"
objectives:
- "Explain key differences between integers and floating-point numbers."
- "Explain key differences between numbers and strings."
- "Use built-in functions to convert between integers, floating-point numbers, and strings."
keypoints:
- "Every value has a type."
- "Use the built-in function `type` to find the type of a value."
- "Types control what operations can be done on values."
- "Strings can be added and multiplied."
- "You can convert numbers to strings or vice versa when operating on them."
- "You can mix integers and floats freely in operations."
- "Variables only change value when something is assigned to them."
---
## Every value has a type

* Every value in a program has a specific type.
* Integer (`int`): represents positive or negative whole numbers like 3 or -512.
* Floating point number (`float`): represents real numbers like 3.14159 or -2.5.
* Character string (usually called "string", `str`): text.
    * Written in either single quotes or double quotes (as long as they match).
    * The quote marks aren't printed when the string is displayed.

## Use the built-in function `type` to find the type of a value

* Use the built-in function `type` to find out what type a value has.
* This works on variables as well.
    * But remember: the *value* has the type: the *variable* is just a label.

~~~
print(type(52))
~~~
{: .language-python}
~~~
<class 'int'>
~~~
{: .output}

~~~
fitness = "average"
print(type(fitness))
~~~
{: .language-python}
~~~
<class 'str'>
~~~
{: .output}

## Types control what operations (or methods) can be performed on a given value

* A value's type determines what the program can do to it.

~~~
print(5 - 3)
~~~
{: .language-python}
~~~
2
~~~
{: .output}

~~~
print("hello" - "h")
~~~
{: .language-python}
~~~
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[1], line 1
----> 1 print("hello" - "h")

TypeError: unsupported operand type(s) for -: 'str' and 'str'
~~~
{: .error}

## You can use the "+" and "*" operators on strings

* "Adding" strings concatenates them.

~~~
full_name = "Ahmed" + " " + "Walsh"
print(full_name)
~~~
{: .language-python}
~~~
Ahmed Walsh
~~~
{: .output}

* Multiplying a string by an integer _N_ creates a new string that consists of that string repeated _N_ times.

~~~
separator = "=" * 10
print(separator)
~~~
{: .language-python}
~~~
==========
~~~
{: .output}


## You can convert numbers to strings or vice versa when operating on them

* You cannot add numbers and strings.

~~~
print(1 + "2")
~~~
{: .language-python}
~~~
---------------------------------------------------------------------------
TypeError                                 Traceback (most recent call last)
Cell In[1], line 1
----> 1 print(1 + "2")

TypeError: unsupported operand type(s) for +: 'int' and 'str'
~~~
{: .error}

* This isn't allowed because it's ambiguous: should `1 + "2"` be `3` or `"12"`?
* Some types can be converted to other types by using the type name as a function.

~~~
print(1 + int("2"))
print(str(1) + "2")
~~~
{: .language-python}
~~~
3
12
~~~
{: .output}

## You can mix integers and floats freely in operations

* Integers and floating-point numbers can be mixed in arithmetic.
* Python 3 automatically converts integers to floats as needed.

~~~
print(f"Half is {1 / 2.0}.")
print(f"Three squared is {3.0 ** 2}.")
~~~
{: .language-python}
~~~
Half is 0.5.
Three squared is 9.0.
~~~
{: .output}

> ## Fractions
>
> What type of value is 3.4? How can you find out?
>
> > ## Solution
> >
> > It is a floating-point number (often abbreviated "float").
> >
> > ~~~
> > print(type(3.4))
> > ~~~
> > {: .language-python}
> > ~~~
> > <class 'float'>
> > ~~~
> > {: .output}
> {: .solution}
{: .challenge}

> ## Automatic type conversion
>
> What type of value is 3.25 + 4?
>
> > ## Solution
> >
> > It is a float: integers are automatically converted to floats as necessary.
> >
> > ~~~
> > result = 3.25 + 4
> > print(f"{result} is a {type(result)}.")
> > ~~~
> > {: .language-python}
> > ~~~
> > 7.25 is a <class 'float'>.
> > ~~~
> > {: .output}
> {: .solution}
{: .challenge}

> ## Choose a type
>
> What type of value (integer, floating-point number or string) would you use to represent each of the following? Some
> of the questions may have more than one good answer!
>
> 1. Number of days since the start of the year.
> 2. Time elapsed from the start of the year until now in days.
> 3. Serial number of a piece of lab equipment.
> 4. A lab specimen's age.
> 5. Current population of a city.
> 6. Average population of a city over time.
>
> > ## Solution
> >
> > The answers to the questions are:
> > 1. Integer, since the number of days would lie between 1 and 365.
> > 2. Floating-point number, since fractional days are required.
> > 3. String if serial number contains letters and numbers, otherwise integer if the serial number consists only of numerals
> > 4. This will vary! How do you define a specimen's age? whole days since collection (integer)? date and time (string)?
> > 5. Choose floating-point to represent population as large aggreates (eg millions), or integer to represent population in units of individuals.
> > 6. Floating point number, since an average is likely to have a fractional part.
> >
> > {: .output}
> {: .solution}
{: .challenge}

> ## Types of division
>
> In Python 3, the `//` operator performs integer floor division, the `/` operator performs floating-point
> division, and the `%` (or _modulo_) operator calculates and returns the remainder from integer division:
>
> ~~~
> print(f"5 // 3 = {5 // 3}")
> print(f" 5 / 3 = {5 / 3}")
> print(f" 5 % 3 = {5 % 3}")
> ~~~
> {: .language-python}
>
> ~~~
> 5 // 3 = 1
>  5 / 3 = 1.6666666666666667
>  5 % 3 = 2
> ~~~
> {: .output}
{: .callout}

> ## How many surveys?
> If `num_subjects` is the number of subjects taking part in a study, and `num_per_survey` is the number that can take
> part in a single survey, write an expression that calculates the number of surveys needed to reach everyone once for
> different values of each variable.
>
> > ## Solution
> > We want the minimum number of surveys that reaches everyone once, which is the rounded-up value of
> > `num_subjects / num_per_survey`. This is equivalent to performing an integer division with `//` and adding 1, so:
> > ~~~
> > num_subjects = 600
> > num_per_survey = 42
> > num_surveys = num_subjects // num_per_survey + 1
> >
> > print(f"If there are {num_subjects} subjects and {num_per_survey} can take each survey, we need {num_surveys} surveys.")
> > ~~~
> > {: .language-python}
> > ~~~
> > If there are 600 subjects and 42 can take each survey, we need 15 surveys.
> > ~~~
> > {: .output}
> {: .solution}
{: .challenge}

> ## Strings to numbers
>
> Where reasonable, `float()` will convert a string to a floating-point number, and `int()` will convert a 
> floating-point number to an integer:
>
> ~~~
> print(f"string to float: {float("3.4")}")
> print(f"float to int: {int(3.4)}")
> ~~~
> {: .language-python}
>
> ~~~
> string to float: 3.4
> float to int: 3
> ~~~
> {: .output}
>
> If the conversion doesn't make sense, however, an error message will occur:
>
> ~~~
> print(f"string to float: {float("Hello world!")}")
> ~~~
> {: .language-python}
>
> ~~~
> ---------------------------------------------------------------------------
> ValueError                                Traceback (most recent call last)
> Cell In[1], line 1
> ----> 1 print(f"string to float: {float("Hello world!")}")
> 
> ValueError: could not convert string to float: 'Hello world!'
> ~~~
> {: .error}
>
> 1. Given this information, what do you expect the following program to do?
> 2. What does it actually do?
> 3. Why do you think it does that?
>
> ~~~
> print(f"Fractional string to int: {int("3.4")}")
> ~~~
> {: .language-python}
>
> > ## Solution
> > What do you expect this program to do? It would not be so unreasonable to expect Python 3 to convert the string 
> > "3.4" to the floating-point number 3.4 and then convert that to the integer 3.
> >
> > However, Python 3 throws a `ValueError`. Why? To be consistent, possibly. If you ask Python to perform two
> > consecutive typecasts, you must do both explicitly in code.
> {: .solution}
{: .challenge}

> ## Arithmetic with different types
>
> Which of the following will print `2.0`?
> Hint: there may be more than one right answer.
>
> ~~~
> first = 1.0
> second = "1"
> third = "1.1"
> ~~~
> {: .language-python}
>
> 1. `first + float(second)`
> 2. `float(second) + float(third)`
> 3. `first + int(third)`
> 4. `first + int(float(third))`
> 5. `int(first) + int(float(third))`
> 6. `2.0 * second`
>
> > ## Solution
> >
> > 1 and 4 will both print `2.0`.
> {: .solution}
{: .challenge}

> ## Complex numbers
>
> Python provides complex numbers, which are written as `1.0+2.0j`.
> If `val` is an imaginary number, its real and imaginary parts can be accessed using _dot notation_ as `val.real`
> and `val.imag`.
>
> 1. Why do you think Python uses `j` instead of `i` for the imaginary part?
> 2. What do you expect `1+2j + 3` to produce?
> 3. What do you expect `4j` to produce?  What about `4 j` or `4 + j`?
>
> > ## Solution
> >
> > 1. Standard mathematics treatments typically use `i` to denote an imaginary number, but Python follows the
> > electrical engineering convention, which uses `j` instead. [You can read more about the decision on 
> > StackOverflow.](https://stackoverflow.com/questions/24812444/why-are-complex-numbers-in-python-denoted-with-j-instead-of-i)
> > 2. `4+2j`
> > 3. 
> >     1. `4j`
> >     2. `SyntaxError`
> > 	3. Depends on the value of `j`!
> {: .solution}
{: .challenge}

{% include links.md %}
