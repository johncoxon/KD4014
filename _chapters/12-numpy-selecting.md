---
title: "Retrieving data from [NumPy] arrays"
teaching: 20
exercises: 20
questions:
- "How can I select data from a [NumPy] array?"
objectives:
- "Index a two-dimensional [NumPy] array."
- "Select columns from a two-dimensional [NumPy] array."
keypoints:
- "All the indexing and slicing that we've used on lists and strings also works on arrays."
- "Use `array[x, y]` to select a single element from a 2D array."
- "Use `array[:, x]` to select a whole column."
---

## All the indexing and slicing that we've used on lists and strings also works on arrays.

[In an earlier chapter]({{ page.root }}/05-lists) we saw how to slice and index a one-dimensional Python list.
Selecting data from a multi-dimensional [NumPy] array is similar, but now we must provide indices or slices for each axis.

## Use `array[x, y]` to select a single element from a 2D array

To select a single element from our two dimensional array we must provide two indices: one which selects the row, and one which selects the column.

For example, to select single values in the array that we created
[in the previous chapter]({{ page.root }}/11-numpy-intro):

~~~
print(f'First value in transmittance: {transmittance[0, 0]}')
~~~
{: .language-python}

~~~
First value in transmittance: 300.0
~~~
{: .output}

~~~
print(f'Middle value in transmittance: {transmittance[50, 2]}')
~~~
{: .language-python}

~~~
Middle value in transmittance: 0.096
~~~
{: .output}

> ## In the Corner
>
> What may also surprise you is that when Python displays an array,
> it shows the element with index `[0, 0]` in the upper left corner
> rather than the lower left.
> This is consistent with the way mathematicians draw matrices
> but different from the Cartesian coordinates.
> The indices are (row, column) instead of (column, row) for the same reason,
> which can be confusing when plotting data.
{: .callout}

![Zero Index](../fig/python-zero-index.png)

## Use `array[:, x]` to select a column
However we are more likely to want to work with particular rows or columns of our data. For this we need to combine slicing and indexing.

The first column of `transmittance` contains the wavelengths. We can select this section and assign it to a variable `wavelengths` using the following command:

~~~
wavelengths = transmittance[:, 0]
~~~
{: .language-python}

~~~
with np.printoptions(precision=2, suppress=True):
    print(wavelengths)
~~~
{: .language-python}

~~~
[ 300. 301. 302. ... 1398. 1399. 1400.]
~~~
{: .output}

(If we wanted to print the whole array, we could add `threshold=2000` to our `np.printoptions`: this would tell [NumPy]
not to trim arrays smaller than 2000 entries long.)

We have to specify two indices/slices (separated by a comma) as this is a two dimensional array (with rows and columns).
The first slice selects all rows, the second index selects the zeroth column.

Look carefully at the slice `[:]` - we have not specified a lower or upper bound. If we don't include the lower
bound, Python uses 0 by default; if we don't include the upper, the slice runs to the end of the
axis, and if we don't include either (i.e., if we just use ':' on its own), the slice includes
everything.

The second column contains the data for the ITO (Indium Tin Oxide). To select this data and assign it to a new variable
we can use a similar command, but now selecting the first column:

~~~
ito_transmittance = transmittance[:, 1]
~~~
{: .language-python}

We can then repeat this for the other materials:

~~~
cds_transmittance = transmittance[:, 1]
si_transmittance = transmittance[:, 2]
gaas_transmittance = transmittance[:, 3]
~~~
{: .language-python}

> ## Selecting a row
>
> Can you work out how to select a row of a two-dimensional array?
>
> > ## Solution
> >
> > If `A` is the two dimensional array, `A[0,:]` will select the first row.
> > This can be shortened to `A[0]`, as the row is the primary axis.
> {: .solution}
{: .challenge}

## Stacking Arrays

Arrays can be concatenated and stacked on top of one another, using [NumPy]'s `vstack` and `hstack` functions for vertical
and horizontal stacking, respectively.

~~~
import numpy as np
>
A = np.array([[1,2,3], [4,5,6], [7, 8, 9]])
print('A = ')
print(A)
>
B = np.hstack([A, A])
print('B = ')
print(B)
>
C = np.vstack([A, A])
print('C = ')
print(C)
~~~
{: .language-python}
>
~~~
A =
[[1 2 3]
 [4 5 6]
 [7 8 9]]
B =
[[1 2 3 1 2 3]
 [4 5 6 4 5 6]
 [7 8 9 7 8 9]]
C =
[[1 2 3]
 [4 5 6]
 [7 8 9]
 [1 2 3]
 [4 5 6]
 [7 8 9]]
~~~
{: .output}


> ## Slicing and Stacking Arrays
>
> Write some additional code that slices the first and last columns of `A`,
> and stacks them into a 3x2 array.
> Make sure to `print` the results to verify your solution.
>
> > ## Solution 1
> >
> > A 'gotcha' with array indexing is that singleton dimensions
> > are dropped by default. That means `A[:, 0]` is a one dimensional
> > array, which won't stack as desired. To preserve singleton dimensions,
> > the index itself can be a slice or array. For example, `A[:, :1]` returns
> > a two dimensional array with one singleton dimension (i.e. a column
> > vector).
> >
> > ~~~
> > D = np.hstack((A[:, :1], A[:, -1:]))
> > print('D = ')
> > print(D)
> > ~~~
> > {: .language-python}
> >
> > ~~~
> > D =
> > [[1 3]
> >  [4 6]
> >  [7 9]]
> > ~~~
> > {: .output}
> {: .solution}
>
> > ## Solution 2
> >
> > An alternative way to achieve the same result is to use [NumPy]'s
> > delete function to remove the second column of A.
> >
> > ~~~
> > D = np.delete(A, 1, 1)
> > print('D = ')
> > print(D)
> > ~~~
> > {: .language-python}
> >
> > ~~~
> > D =
> > [[1 3]
> >  [4 6]
> >  [7 9]]
> > ~~~
> > {: .output}
> {: .solution}
{: .challenge}

{% include links.md %}
