---
title: "Visualizing data with Matplotlib"
teaching: 20
exercises: 30
questions:
- "How can I plot my data?"
- "How can I save my plot for publishing?"
objectives:
- "Plot simple graphs from data."
keypoints:
- "Use the `pyplot` library from `matplotlib` for creating simple visualizations"
- "Basic plots can be generated quickly with matplotlib"
- "To group similar plots we use a figure and subplots"
- "There are many ways to plot and customise plots using matplotlib"
---

## Use the `pyplot` library from `matplotlib` for creating effective visualizations

The mathematician Richard Hamming once said, "The purpose of computing is insight, not numbers," and
the best way to develop insight is often to visualize data. Visualization deserves an entire
lecture of its own, but we can explore a few features of Python's `matplotlib` library here. While
there is no official plotting library, `matplotlib` is the _de facto_ standard. Let's import it:

~~~
import matplotlib
~~~
{: .language-python}

Everytime we use a function from this library -- say the `plot` function -- we need to prepend it with the library name
`matplotlib.pyplot`. Typing `matplotlib.pyplot.plot` many times is quite repetative and can lead easily to typographical
mistakes. Instead we can import the library with a shortened nickname, as we did with [NumPy].

~~~
import matplotlib.pyplot as plt
~~~
{: .language-python}

Now each time we want to use the `plot` function we can call it using `plt.plot` instead.

## Basic plots can be generated quickly with matplotlib

Let's take a look at the transmittance data for the ITO that we loaded in
[the previous chapters]({{ page.root }}/12-numpy-selecting):

~~~
plt.plot(ito_transmittance)
plt.show()
~~~
{: .language-python}

![](../fig/transmittance-1.png)

Here we have asked asked `matplotlib.pyplot` (which we've shortened to `plt`) to create and display a line graph of the
ITO transmittance values.

This is a good start, but at the moment it's a flawed plot: the x-axis and y-axis are unlabelled, and the x-axis doesn't
have any physical significance; it's just an integer range. Instead we can ask matplotlib to plot a line graph of
transmittance vs wavelength. We can also add a labelled axes and a title:

~~~
plt.plot(wavelengths, ito_transmittance)
plt.xlabel("Wavelength (nm) ")
plt.ylabel("Transmittance (%)")
plt.title("ITO transmittance")
plt.show()
~~~
{: .language-python}

![](../fig/transmittance-2.png)

We can easily extend this to plot multiple lines. We also each line and create a legend so we can differentiate between each material.

~~~
plt.plot(wavelengths, ito_transmittance, label='ITO')
plt.plot(wavelengths, cds_transmittance, label='CdS')
plt.plot(wavelengths, si_transmittance, label='Si')
plt.plot(wavelengths, gaas_transmittance, label='GaAs')

plt.xlabel("Wavelength (nm)")
plt.ylabel("Transmittance (%)")
plt.legend()
plt.show()
~~~
{: .language-python}

![](../fig/transmittance-3.png)

### Using `Figure` and `Axes` objects

Above, we have just called `plt.plot` repeatedly to add lines to our plot, then labelled it below. However, we can also
create a `Figure` and an `Axes` manually, rather than using `plt.plot`. We can do this like so:

~~~
fig = plt.figure()
ax = fig.add_subplot()
print(type(fig), type(ax))
~~~
{: .language-python}

~~~
<class 'matplotlib.figure.Figure'> <class 'matplotlib.axes._axes.Axes'>
~~~
{: .output}

We can then plot things on our new `ax` object and label it, like this:

~~~
ax.plot(wavelengths, ito_transmittance, label='ITO')
ax.plot(wavelengths, cds_transmittance, label='CdS')
ax.plot(wavelengths, si_transmittance, label='Si')
ax.plot(wavelengths, gaas_transmittance, label='GaAs')

ax.set(xlabel = "Wavelength (nm)", ylabel = "Transmittance (%)")
ax.legend()

plt.show()
~~~
{: .language-python}

Initially, this might seem a bit silly: it gives us exactly the same results but it takes more effort! But it turns out
that this unlocks some more advanced features in matplotlib, like using multiple `Axes` at the same time to plot
different things or even having multiple `Figure` objects to have entirely different pages of plots all plotting at the
same time.

If we want multiple different `Axes` objects which are related to one another, we can use the `fig.subplots()` function.
This function lets us specify a number of rows and columns of plots that we want, and even lets us ask matplotlib to
share the x-axes and y-axes between those plots if we'd like to. We can also use the `figsize` keyword argument to
specify how big our page should be (this also works with `plt.figure` and various other functions).

Once we have our `Axes` objects, we can use the `set` method to set their titles, x-axis labels and y-axis labels. We'll
give each of the plots a title, and then we'll set y-axis labels on the two left-hand plots and x-axis labels on the
two bottom plots. Then we'll call `fig.tight_layout`, which asks matplotlib to reduce the amount of space between the
axes.

Finally, instead of just having the plot in our [Jupyter] Notebook, we'll save the plot to a file using the `savefig`
method, and save the file as `transmittance.png`. (We could choose a number of different file formats, including `pdf`,
but let's use `png` for now.)

~~~
fig, ax = plt.subplots(2, 2, figsize=(10, 10), sharex="all", sharey="all")

ax[0, 0].plot(wavelengths, ito_transmittance)
ax[0, 0].set(title="ITO", ylabel="Transmittance (%)")

ax[0, 1].plot(wavelengths, cds_transmittance)
ax[0, 1].set(title="CdS")

ax[1, 0].plot(wavelengths, si_transmittance)
ax[1, 0].set(title="Si", xlabel="Wavelength (nm)", ylabel="Transmittance (%)")

ax[1, 1].plot(wavelengths, gaas_transmittance)
ax[1, 1].set(title="GaAs", xlabel="Wavelength (nm)")

fig.tight_layout()

fig.savefig("transmittance.png")
~~~
{: .language-python}

![](../fig/transmittance-4.png)

An interesting thing to note, here, is that `ax` is a [NumPy] array of `Axes` objects when we use `plt.subplots` to
generate multiple subplots! That's why we can index it like a [NumPy] array.

# There are many ways to plot and customise plots using matplotlib

We are only touching the surface of plotting with matplotlib. There are hundreds of different types of plot, and
thousands of ways to customise your plot. A good starting point for exploring the options is by looking online.
The [official matplotlib gallery](https://matplotlib.org/stable/gallery/index) and the
[Python graph gallery](https://www.python-graph-gallery.com/matplotlib/) have lots of code examples.

> ## Scatter plots
>
> Scatter plots are useful for identifying the association between two variables. For example, we could measure the > speed of a car at equal intervals between 0 and 10 seconds (inclusive) as 2, 4.2, 6.1, 8.3, 9.9 m/s. Scatter plot > this data.
>
> > ## Solution
> > ~~~
> > import matplotlib.pyplot as plt
> > import numpy as np
> >
> > time = np.linspace(0,10,5)
> > speed = np.array([2,4.2,6.1,8.3,11.2])
> >
> > fig, ax = plt.subplots(1, 1)
> > ax.scatter(time,speed)
> > ax.set(xlabel = "time (s)", ylabel = "speed (m/s)")
> > ~~~
> > {: .language-python}
> {: .solution}
{: .challenge}

> ## Plot Scaling
>
> Why do all of our plots stop just short of the upper end of our graph?
>
> > ## Solution
> > Because matplotlib normally sets x and y axes limits to the min and max of our data
> > (depending on data range)
> {: .solution}
>
> If we want to change this, we can use the `set_ylim(min, max)` method of each 'Axes', or use `set(ylim=(min, max))`.
> For example:
>
> ~~~
> ax[0, 0].set(ylim = (0, 6))
> ~~~
> {: .language-python}
>
> Update your plotting code to set a different scale.
> (Hint: you can make use of the `max` and `min` methods to help.)
>
> > ## Solution 1
> > ~~~
> > ax[1, 1].set_ylabel('min')
> > ax[1, 1].plot(np.min(transmittance, axis=0))
> > ax[1, 1].set_ylim(0,6)
> > ~~~
> > {: .language-python}
> {: .solution}
>
> > ## Solution 2
> > ~~~
> > # A more automated approach
> > min_data = np.min(transmittance, axis=0)
> > ax[1, 1].set_ylabel('min')
> > ax[1, 1].plot(min_data)
> > ax[1, 1].set_ylim(np.min(min_data), np.max(min_data) * 1.1)
> > ~~~
> > {: .language-python}
> {: .solution}
{: .challenge}


> ## Moving Plots Around
>
> Modify the program to display the four plots next to each other
> instead of in a 2x2 arrangement.
>
> > ## Solution
> > You need to modify the numbers in the `plt.subplots` call, and the `ax` object will now be indexed differently.
> > ~~~
> > import numpy as np
> > import matplotlib.pyplot as plt
> >
> > fig, ax = plt.subplots(1, 4, figsize=(20, 5), sharex="all", sharey="all")
> >
> > ax[0].plot(wavelengths, ito_transmittance)
> > ax[0].set(title="ITO", xlabel="Wavelength (nm)", ylabel="Transmittance (%)")
> >
> > ax[1].plot(wavelengths, cds_transmittance)
> > ax[1].set(title="CdS", xlabel="Wavelength (nm)")
> >
> > ax[2].plot(wavelengths, si_transmittance)
> > ax[2].set(title="Si", xlabel="Wavelength (nm)")
> >
> > ax[3].plot(wavelengths, gaas_transmittance)
> > ax[3].set(title="GaAs", xlabel="Wavelength (nm)")
> >
> > fig.tight_layout()
> >
> > fig.savefig("transmittance_in_a_row.png")
> > ~~~
> > {: .language-python}
> {: .solution}
{: .challenge}

{% include links.md %}
