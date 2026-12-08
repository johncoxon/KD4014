---
title: "Running Python"
teaching: 20
exercises: 20
questions:
- "How can I run Python programs?"
objectives:
- "Launch [Jupyter] Notebook, create new notebooks, and exit."
- "Create [Markdown] cells in a notebook."
- "Create and run Python cells in a notebook."
keypoints:
- "Python programs are plain text files."
- "Use [Jupyter] Notebook for editing and running Python."
- "Use the keyboard and mouse to select and edit cells."
- "[Jupyter] Notebook will turn [Markdown] into pretty-printed text."
---
## Python programs are plain text files

* They have the `.py` extension to let everyone (including the operating system) know it is a Python program. This is 
  convention, not a requirement.
* You can write `.py` files using a text editor such as TextEdit (Mac, select Plain Text Mode) or Notepad (Windows).

## [Jupyter] Notebooks are used for editing *and* running Python

* [Jupyter] Notebook files have the extension `.ipynb` to distinguish them from plain-text Python programs.
* The [Anaconda] package manager is an automated way to install the [Jupyter] notebook. It also installs some extra
  libraries that are useful for scientific computing (e.g. [NumPy], [matplotlib] and [SciPy]).
* The [Jupyter] Notebook server runs locally on your machine only and does not use an internet connection. The server
  sends messages to your web browser.
* So the server does the work (is the brain) and the web browser renders the notebook.
* [Jupyter] Notebooks have several useful features:
    * You can easily type, edit, and copy and paste blocks of code.
    * You can annotate your code with links, different sized text, bullets, etc. to make it more accessible to you and
      your collaborators.
    * You can display figures next to the code that produces them to tell a complete story of the analysis.

![Example Jupyter Notebook](../fig/0_jupyter_notebook_example.jpg)
*Screenshot of a [Jupyter Notebook on quantum mechanics](https://github.com/jrjohansson/qutip-lectures) by Robert Johansson*

> ## How [Jupyter] notebooks are stored
>
> * The notebook file is stored in a format called [JSON].
> * Just like a webpage, what's saved looks different from what you see in your browser.
> * This format allows [Jupyter] to mix source code, text, and images, all in one file.
{: .callout}

## [Jupyter] Notebook has command and edit modes

* Open a new notebook from the dropdown menu (that says "New") in the top right corner of the file browser page.
* Each notebook contains one or more cells that contain code, text, or images.

> ## Code versus text
>
> * We often use the term "code" to mean "the source code of software written in a language such as Python".
> * A "code cell" in a notebook is a cell that contains software.
> * A "text cell" is one that contains ordinary prose written for human beings.
{: .callout}

* If you press Esc and Return alternately, the outer border of your code cell will change from gray/blue to green.
    * The difference in color is subtle!
* These are the command (grey) and edit (green) modes of your notebook.
* In command mode, pressing Ctrl+Shift+H (Windows) or Shift-Cmd-H (Mac) will provide a list of all the shortcut keys.
* Command mode alows you to edit notebook-level features, and edit mode changes the content of cells.
* When in command mode,
    * The B key will make a new cell below the currently selected cell.
    * The A key will make one above.
    * The X key will delete the current cell.
    * The Z key will undo your last cell deletion.
* All actions can be done using the menus, but there are lots of keyboard shortcuts to speed things up.
* If you remember the Ctrl+Shift+H (Windows) or Shift-Cmd-H (Mac) shortcut, you will be able to find out all the rest.

> ## Command versus edit mode
>
> 1. In your notebook, are you currently in command or edit mode?
> 2. Switch between the modes.
> 3. Use the shortcuts to generate a new cell.
> 4. Use the shortcuts to delete a cell.
>
> > ## Solution
> >
> > 1. Command mode has a grey border and edit mode has a green border.
> > 2. Use Esc and Return to switch between modes.
> > You need to be in command mode (hit Esc if your cell is green). Type B or A.
> > You need to be in command mode (hit Esc if your cell is green). Type X.
> >
> {: .solution}
{: .challenge}

## Use the keyboard and mouse to select and edit cells

* Pressing the Return key turns the border green and engages edit mode, which allows you to type within the cell.
* Because we want to be able to write many lines of code in a single cell, pressing the Return key when in edit mode 
  (green) moves the cursor to the next line in the cell just like in a text editor.
* We need some other way to tell the Notebook we want to run what's in the cell.
* Pressing Shift and Return together will execute the contents of the cell.
* Notice that the Shift and Return keys on the right of the keyboard are right next to each other.

## [Jupyter] Notebook will turn [Markdown] into pretty-printed text

* Notebooks can also render [Markdown].
    * A simple plain-text format for writing lists, links, and other things that might go into a web page.
* Turn the current cell into a [Markdown] cell by entering command mode and pressing the M key.
* `[ ]:` will disappear to show it is no longer a code cell and you will be able to write in [Markdown].
* Turn the current cell into a Code cell by entering command mode and pressing the Y key.

## How [Markdown] is rendered in your notebook

<div class="row">
  <div class="col-md-6" markdown="1">
~~~
* Use asterisks
* to create
* bullet lists.
~~~
  </div>
  <div class="col-md-6" markdown="1">
* Use asterisks
* to create
* bullet lists.
  </div>
</div>

<div class="row">
  <div class="col-md-6" markdown="1">
~~~
1. Use numbers
2. to create
3. numbered lists.
~~~
  </div>
  <div class="col-md-6" markdown="1">
1. Use numbers
2. to create
3. numbered lists.
  </div>
</div>

<div class="row">
  <div class="col-md-6" markdown="1">
~~~
*  You can use indents
	*  To create sublists
	*  of the same type
*  Or sublists
	1. Of different
	2. types
~~~
  </div>
  <div class="col-md-6" markdown="1">
*  You can use indents
	*  To create sublists
	*  of the same type
*  Or sublists
	1. Of different
	2. types
  </div>
</div>

<div class="row">
  <div class="col-md-6" markdown="1">
~~~
# A Level-1 Heading
~~~
  </div>
  <div class="col-md-6" markdown="1">
# A Level-1 Heading
  </div>
</div>

<div class="row">
  <div class="col-md-6" markdown="1">
~~~
## A Level-2 Heading (etc.)
~~~
  </div>
  <div class="col-md-6" markdown="1">
## A Level-2 Heading (etc.)
  </div>
</div>

<div class="row">
  <div class="col-md-6" markdown="1">
~~~
Line breaks
don't matter.

But blank lines
create new paragraphs.
~~~
  </div>
  <div class="col-md-6" markdown="1">
Line breaks
don't matter.

But blank lines
create new paragraphs.
  </div>
</div>

<div class="row">
  <div class="col-md-6" markdown="1">
~~~
[Create links](http://software-carpentry.org) with `[...](...)`.
Or use [named links][data_carpentry].

[data_carpentry]: http://datacarpentry.org
~~~
  </div>
  <div class="col-md-6" markdown="1">
[Create links](http://software-carpentry.org) with `[...](...)`.
Or use [named links][data_carpentry].

[data_carpentry]: http://datacarpentry.org
  </div>
</div>

> ## Creating lists in [Markdown]
>
> Create a nested list in a [Markdown] cell in a notebook that looks like this:
>
> 1. Get funding.
> 2. Do work.
>     * Design experiment.
>     * Collect data.
>     * Analyze.
> 3. Write up.
> 4. Publish.
>
> > ## Solution
> >
> > This challenge integrates both the numbered list and bullet list.
> > Note that the bullet list is indented 2 spaces so that it is inline with the items of the numbered list.
> > ~~~
> > 1. Get funding.
> > 2. Do work.
> >    * Design experiment.
> >    * Collect data.
> >    * Analyze.
> > 3. Write up.
> > 4. Publish.
> > ~~~
> > {: .language-markdown}
> {: .solution}
{: .challenge}

> ## More mathematics
>
> What is displayed when a Python cell in a notebook that contains several calculations is executed? For example, what
> happens when this cell is executed?
>
> ~~~
> 7 * 3
> 2 + 1
> ~~~
> {: .language-python}
>
> > ## Solution
> >
> > Python returns the output of the last calculation.
> > ~~~
> > 3
> > ~~~
> > {: .language-python}
> {: .solution}
{: .challenge}

> ## Change an existing cell from code to [Markdown]
>
> What happens if you write some Python in a code cell and then you switch it to a [Markdown] cell?
> For example, put the following in a code cell:
>
> ~~~
> x = 6 * 7 + 12
> print(x)
> ~~~
> {: .language-python}
>
> And then run it with Shift and Return to be sure that it works as a code cell. Now go back to the cell, hit Esc and 
> press M to switch the cell to [Markdown] and try to run it with Shift and Return. What happened and how might this be
> useful?
>
> > ## Solution
> >
> > The Python code gets treated like [Markdown] text. The lines appear as if they are part of one contiguous paragraph.
> > This could be useful to temporarily turn on and off cells in notebooks that get used for multiple purposes.
> > ~~~
> > x = 6 * 7 + 12 print(x)
> > ~~~
> > {: .language-markdown}
> {: .solution}
{: .challenge}

> ## Equations
>
> Standard [Markdown] (such as we're using for these notes) won't render equations, but Jupyter Notebook will using
> [LaTeX]. Create a new [Markdown] cell and enter the following:
>
> ~~~
> $\sum_{i=1}^{N} 2^{-i} \approx 1$
> ~~~
>
> (It's probably easier to copy and paste.)
> 
> 1. What does it display?
> 2. What do you think the underscore, `_`, circumflex, `^`, and dollar sign, `$`, do?
>
> > ## Solution
> >
> > 1. The notebook shows the equation as it would be rendered from [LaTeX] equation syntax.
> > 2. The dollar sign, `$`, is used to tell markdown that the text in between is a [LaTeX] equation.
> > 
> > If you're not familiar with [LaTeX]:
> > * The underscore, `_`, is used for subscripts.
> > * The circumflex, `^`, is used for superscripts.
> > * A pair of curly braces, `{` and `}`, is used to group text together so that the statement `i=1` becomes the
> >   subscript and `N` becomes the superscript.
> >     * Similarly, `-i` is in curly braces to make the whole statement the superscript for `2`.
> > * `\sum` and `\approx` are [LaTeX] commands for "sum over" and "approximate" symbols.
> {: .solution}
{: .challenge}

{% include links.md %}
