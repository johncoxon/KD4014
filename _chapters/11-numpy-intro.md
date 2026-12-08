---
title: "Storing data in Numpy arrays"
teaching: 20
exercises: 25
questions:
- "What is a Numpy array and when is it useful?"
- "How can I import and clean data in Python?"
objectives:
- "Read tabular data from a file into a program using [NumPy]"
- "Describe the key features and use-cases of a Numpy n-dimensional array"
- "Clean data for easier file parsing"
- "Save data to a file"
- "Create Numpy arrays"
- "Create an automatic counter within a FOR loop"
- "Iterate through 1d and 2d Numpy arrays"
keypoints:
- "Use the [NumPy] library to work with numerical data in Python"
- "The `np.loadtxt` function is used to read in .csv data"
- "Built-in Python functions can be used to read file headings"
- "To save the data to memory we can assign it to a variable"
- "An array is a central data structure of the [NumPy] library"
- "Extra information about an array are stored as attributes"
- "The `npsavetxt` function is used to write data to a file"
- "`np.linspace` generates evenly spaced numbers over a given interval"
- "The `enumerate` function allows us to have an automatic counter within a `for` loop"
---

## Use the [NumPy] library to work with numerical data in Python

In this tutorial we will use [NumPy] to read in experimental data.
In order to load this data, we need to access
(`import` in Python terminology) a library called [NumPy]. In general you should use this
library if you want to do fancy things with numbers, especially if you have matrices or arrays. We
can import [NumPy] using:

~~~
import numpy
~~~
{: .language-python}

> ## [NumPy] or Pandas?
>
> Another common Python package for working with 2-dimensional tabular data is [Pandas]. If you have heterogeneous data
> -- columns with different data-types (strings and floats for example) -- Pandas might be a good choice. If you are
> applying mathematical operations to multi-dimensional arrays, Numpy is a good choice. [NumPy] typically consumes less
> memory than Pandas, but this only becomes noticeable for very large arrays. For relatively small 2-dimensional table
> of floats, either will work well.
{: .callout}

> ## Scientists Dislike Typing
>
> You will see that [a lot of example code online](http://www.scipy.org/getting-started.html#an-example-script) uses a
> shortcut to import [NumPy], like this: `import numpy as np`. If you ever see Python code online using a [NumPy] function
> with `np` (for example, `np.loadtxt(...)`), it's because they've used this shortcut. Because this is so widely used,
> we will use this convention throughout the rest of the course, so write:
{: .callout}

~~~
import numpy as np
~~~
{: .language-python}


## The `loadtxt` function is used to read in .csv data

To load the data file we can use the expression `np.loadtxt(...)`. This is a function call that asks Python to run the
function `loadtxt` which belongs to the [NumPy] library.

~~~
np.loadtxt("transmittance.csv", delimiter=",", skiprows=1)
~~~
{: .language-python}

Since we haven't told the notebook to do anything else with the function's output, the notebook displays it. In this
case, that output is the data we just loaded. By default, only a few rows and columns are shown (with `...` to omit
elements when displaying big arrays). Also note that, to save space, Python displays numbers as `1.` instead of `1.0`
when there's nothing after the decimal point.

Here, `np.loadtxt` has three arguments:
1. The name of the file we want to read.
2. The delimiter which separates data values in the file.
3. The number of rows to skip when reading the file. (The first row contains column names, and so we ask [NumPy] to skip
   this.)


### What is the meaning of this data?

This data we have read in is transmittance data from a UV-Vis experiment. When light interacts with a medium some of it
will be transmitted, reflected or absorbed. Transmittance is the intensity of the transmitted radiation leaving the
medium, normalised by the intensity of the radiation entering the medium. As such it is usually expressed as a
percentage. The rows contain the data for each wavelength, and the columns contain the data for different materials.

## Built-in Python functions can be used to read file headings

To read in the column headings we can use Python:

~~~
with open("transmittance.csv") as f:
    header = f.readline()

print(header)
~~~
{: .language-python}

~~~
'\ufeffWavelength (nm),Transmittance ITO (%),Transmittance CdS (%),Transmittance Si (%),Transmittance GaAs (%)\n'
~~~
{: .output}

What does the `with` do? This is a _context manager_. In this case, it opens the file `transmittance.csv` as the object
`f`, but only for the part that's indented below the `with` statement. The file is closed once we stop indenting our
code. This means we don't have to worry about files staying open in RAM and slowing our computer down.

Note that `open` and `readline` are *not* in the [NumPy] library - they are just built-in Python functions.

Also note that when you get the output above, there may be some rogue characters that are a relic from the file that
originally held these data. To remove these characters we can specify the `encoding` keyword:

~~~
with open("transmittance.csv", encoding='utf-8-sig') as f:
    header = f.readline()

print(header)
~~~
{: .language-python}

~~~
'Wavelength (nm),Transmittance ITO (%),Transmittance CdS (%),Transmittance Si (%),Transmittance GaAs (%)\n'
~~~
{: .output}

We can now see that the first heading corresponds to wavelength, the second to ITO transmittance, the third to
CdS transmittance and so on. Note that the `\n` denotes a newline character: it is not unicode.

## To save the data to memory we can assign it to a variable

Note that our call to `np.loadtxt` read our file but didn't save the data in memory. To do that, we need to assign the
array to a variable. Just as we can assign a single value to a variable, we can also assign an array of values to a
variable using the same syntax. Let's re-run `np.loadtxt` and save the returned data:

~~~
transmittance = np.loadtxt("transmittance.csv", delimiter=",", skiprows=1)
~~~
{: .language-python}

This statement doesn't produce any output because we've assigned the output to the variable `transmittance`.
If we want to check that the data have been loaded, we can print the variable's value:

~~~
transmittance = np.loadtxt("transmittance.csv", delimiter=",", skiprows=1)
print(transmittance)
~~~
{: .language-python}

## An array is a central data structure of the [NumPy] library

First, let's ask what type of thing `transmittance` refers to:

~~~
print(type(transmittance))
~~~
{: .language-python}

~~~
<class 'np.ndarray'>
~~~
{: .output}

The output tells us that `transmittance` currently refers to a n-dimensional array, the functionality for which is
provided by the [NumPy] library.

An array is a central data structure of the [NumPy] library. An array is a grid of values that can be indexed in various
ways. The elements are all of the same type, referred to as the array dtype.

> ## Arrays vs lists
>
> You may wonder why we care about Numpy arrays, when we already have Python lists. A [NumPy] array holds on a single type
> of data, whilst lists can hold elements of different types. This makes [NumPy] more efficient in memory usage. It also
> makes it quicker to iterate through a [NumPy] array and manipulate elements in the array. Arrays are more suited to
> mathematical tasks as the operations are element-by-element. For example, what happens when we multiply a list by a
> integer? Is this what we would expect to see when working with vectors?
{: .callout}

The `type` function tells us that a variable is a [NumPy] array but won't tell you the type of thing inside the array.
To find out the type of the data contained in the [NumPy] array we can print the `dtype` attribute.

~~~
print(transmittance.dtype)
~~~
{: .language-python}

~~~
'float64'
~~~
{: .output}

This tells us that the [NumPy] array's elements are floating-point numbers.

## Extra information about an array are stored as attributes

When we created the variable `transmittance` to store our absorption data, we didn't just create the array; we also
created information about the array, called attributes. This extra information describes `transmittance` in the same way
an adjective describes a noun. For example, `transmittance.shape` is an attribute of `transmittance` which describes the
dimensions of `transmittance`.

~~~
print(transmittance.shape)
~~~
{: .language-python}

~~~
(1101, 5)
~~~
{: .output}

The output tells us that the `transmittance` array variable contains 11 rows and 1101 columns. Note that we use the same
dotted notation for the attributes of variables that we use for the functions in libraries because they have the same
part-and-whole relationship.

## The `savetxt` function is used to write data to a file

If we want to save a file with clean header data (without the unicode) we can use the [NumPy] `savetxt` function:

~~~
np.savetxt("transmittance_cleaned.csv", transmittance, header=header)
~~~
{: .language-python}

Now when we read this in we do not need to specify the unicode encoding, as the unicode is no longer there!

~~~
with open("transmittance_cleaned.csv") as f:
    header = f.readline()
print(header)
~~~
{: .language-python}

~~~
'# Wavelength (nm),Transmittance ITO (%),Transmittance CdS (%),Transmittance Si (%),Transmittance GaAs (%)\n'
~~~
{: .output}

Note that Numpy has inserted a `#` at the start of the header line to indicate that it is a comment and should be
ignored. However, there are some issues with the new file:

1. [NumPy] has inserted a blank line with a `#` in front of it.
2. [NumPy] has also written the file without commas separating each data value, which means that this is no longer a
   valid `csv` file. `csv` stands for Comma Separated Values, and so they're inherent to the filetype!
3. The numbers are no longer as easily readable. Open `transmittance.csv` and `transmittance_cleaned.csv` and compare:
   the latter file is harder to interpret than the former.

Point 1 is happening because our header string ends in `\n`, which is a newline character. We need to replace that `\n`
in the string with an empty string to get rid of our second `#`, which we can do with the `replace` method like this:
~~~
header.replace("\n", "")
~~~
{: .language-python}

Point 2 is happening because we haven't told [NumPy] what delimiter to use. We can tell it to use a comma in the same way
we did with `np.loadtxt`.

Point 3 is happening because we haven't told [NumPy] how to format our numbers in the file. We can format the numbers
with [format specifications](https://docs.python.org/3/library/string.html#formatspec). While there are _lots_ of
options here, the key ones are `X.Yf` and `Xd`. In these, `X` is the number of numbers you want before the decimal place
and `Y` is the number afterwards: `f` refers to a `float` format and `d` refers to an integer format.

As such, if we use the code
~~~
np.savetxt("transmittance_cleaned.csv", transmittance,
           header=header.replace("\n", ""),  # fixes Point 1
           delimiter=",",  # fixes point 2
           fmt=["%3d", "%.3f", "%.3f", "%.3f", "%.3f"])  # fixes point 3
~~~
{: .language-python}

We will get much nicer output in our file, and we can read it back in with

~~~
np.loadtxt("transmittance_cleaned.csv", delimiter=",")
~~~
{: .language-python}

## Create an array for storing data yet-to-be-generated using `np.zeros`

In the previous example we imported data from a file as a Numpy array. However it may be that we want to create a [NumPy]
array which stores calculation data that is generated within the code itself. For example, we may want to calculate the
velocity of a ball at 50 points in time between 0 and 10 seconds inclusive. First we create an empty [NumPy] array with
the correct dimensions:

~~~
velocity_array = np.zeros(50)  # empty array to hold calculated values
~~~
{: .language-python}

## Use `np.linspace` to generate evenly spaced numbers over a given interval.

To specify the times at which we take measurements of the ball speed we can use the `np.linspace` function. This will
generate an array with 51 elements, each of which is evenly spaced between 0 and 10 (inclusive).

~~~
times = np.linspace(0, 10, 51) # times between 0 and 10s
~~~
{: .language-python}

> ## Human readability
> When using `np.linspace`, remember that because the result includes both 0 and 10, having 50 elements will not give us
> nice round numbers: using 51 elements will give us those!
{: .callout}

## The `enumerate` function allows us to have an automatic counter within a `for` loop

Enumerate is a Python built-in function. It allows us to have an automatic counter within a `for` loop. The best way to understand `enumerate` is to see it in action.

~~~
for index, value in enumerate([10,20,30]):
    print("index is: ", index)
    print("value is: ", value)
~~~
{: .language-python}

~~~
index is: 0
value is: 10
index is: 1
value is: 20
index is: 2
value is: 30
~~~
{: .output}

We can use `enumerate` to index the velocity array as we iterate through the `for` loop.

~~~
from scipy.constants import g

v_0 = 0.0    # Initial velocity in metres per second
velocity_array = np.zeros(50)    # Empty array to hold calculated values

for index, time in enumerate(times):
       velocity_array[index] = v_0 + g * time
~~~
{: .language-python}

Finally, we can use `np.around` to round the calculated velocities to 2 decimal places.

~~~
np.around(velocity_array, decimals=2)
~~~
{: .language-python}

Although this approach generates the correct velocity values, we can use [Numpy operations] to write more readable code in fewer lines. This will be explored further in the following question.

We can also use `np.printoptions`, which might work better. This is another _context manager_, which in this case changes the way [NumPy] prints arrays but only for the lines that are indented under the `with` statement.
~~~
with np.printoptions(precision=2, suppress=True):
    print(velocity_array)
~~~
{: .language-python}

~~~
[ 0.   2.   4.   6.   8.01 10.01 12.01 14.01 16.01 18.01 20.01 22.01
 24.02 26.02 28.02 30.02 32.02 34.02 36.02 38.03 40.03 42.03 44.03 46.03
 48.03 50.03 52.04 54.04 56.04 58.04 60.04 62.04 64.04 66.04 68.05 70.05
 72.05 74.05 76.05 78.05 80.05 82.06 84.06 86.06 88.06 90.06 92.06 94.06
 96.07 98.07]
~~~
{: .output}


> ## Creating two-dimensional Numpy arrays
>
> Create a two-dimensional velocity with 4 rows and 5000 columns. Each row corresponds to a different starting
> velocity value
> (-10,0,10,20 m/s) and each column corresponds to an evenly spaced point in time (between 0 and 100 seconds
> inclusive). Use two nested for loops to iterate through the array and populate each element with the corresponding
> velocity for that particular starting velocity and time.
>
> > ## Solution
> >
> > ~~~
> > import numpy
> >
> > g = 9.81 # acceleration due to gravity in m/s^2
> > v_0_array = np.array([-10,0,10,20]) # starting velocities in m/s
> > times = np.linspace(0,100,5000) # times between 0 and 10s
> > velocity_array = np.zeros((4,5000)) # empty array to hold calculated values
> >
> > for i, v_0 in enumerate(v_0_array):
> >  for j,time in enumerate(times):
> >       velocity_array[i,j] = v_0 + g*time
> > ~~~
> > {: .language-python}
> {: .solution}
>
> For loops can be computationally inefficient. To speed up this calculation we can make use of vectorized
> operations in np. Use [Numpy operations](https://np.org/doc/stable/user/quickstart.html#basic-operations) and [broadcasting](https://np.org/doc/stable/user/basics.broadcasting.html) to re-write this code so it executes faster. To measure the
> execution
> time you can use the
> [`%%timeit` [Jupyter] magic command](https://ipython.readthedocs.io/en/stable/interactive/magics.html#magic-timeit).
>
> > ## Solution
> >
> > ~~~
> > import numpy
> >
> > g = 9.81 # acceleration due to gravity in m/s^2
> > v_0 = np.array([[-10,0,10,20]]).transpose() # starting velocities in m/s
> > times = np.array([np.linspace(0,100,5000)]) # times between 0 and 10s
> > velocity_array = v_0 + g*times
> > ~~~
> > {: .language-python}
> {: .solution}
>
> Note that the `v_0` array in the example code above is transposed to allow
> [Numpy broadcasting](https://np.org/doc/stable/user/basics.broadcasting.html) between
> two differently shaped arrays
{: .challenge}

> ## Python round vs Numpy round.
>
> Why will the following code produce an error?
>
> ~~~
> import numpy
> import math
>
> x = np.array([2,6,7])
> print(math.sqrt(x))
> ~~~
> {: .language-python}
>
> > ## Solution
> >
> > This code will produce an error because `math.sqrt` can only take the square root of python scalars
> > (integers or floats) - it can't take a Numpy array as an argument.
> > To find the square root of elements in an array we must use `np.sqrt`.
> > Numpy takes the square root
> > [element-wise](https://scipy-lectures.org/intro/numpy /operations.html#elementwise-operations).
> >
> {: .solution}
{: .challenge}

{% include links.md %}
