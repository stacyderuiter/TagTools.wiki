# Matlab
The tag tool kit originated in matlab, so many of the file in/out and calibration tools will be translated from matlab to octave and R. Matlab is paid software (you need a license to install it).  Getting started in Matlab:
 * [https://www.mathworks.com/support/learn-with-matlab-tutorials.html](https://www.mathworks.com/support/learn-with-matlab-tutorials.html) (requires a mathworks account)
 * [https://www.tutorialspoint.com/matlab](https://www.tutorialspoint.com/matlab)

# Octave
Octave is being developed as a free alternative to matlab. Its capabilities have really matured recently, and in it you can use nearly exactly the same code as in matlab to achieve the same results.

## Getting Octave
You can download the software at [https://www.gnu.org/software/octave/](https://www.gnu.org/software/octave/).

## Learning Octave
Some online tutorials are available:

* [on the Octave Wiki](http://wiki.octave.org/GNU_Octave_Wiki#Tutorials.2FExamples)
* [in a Wikibook](https://en.wikibooks.org/wiki/Octave_Programming_Tutorial/Getting_started)

# R
R is free statistical computing software. We will use it via the RStudio IDE.

## Getting R and RStudio
First, install R from [https://cran.r-project.org/](https://cran.r-project.org/). Then, install RStudio from [https://www.rstudio.com/products/rstudio/download2/](https://www.rstudio.com/products/rstudio/download2/) -- the Desktop, open-source version.

There are some [more detailed installation instructions](https://rsconnect.calvin.edu:3939/content/93/) available, too.

## Using R and RStudio
Some tutorials for getting started in R via RStudio:


* Tutorial: [R basics](https://rsconnect.calvin.edu:3939/content/141/) from Calvin STAT courses
* Tutorial: [R programming](https://rstudio.cloud/learn/primers/1.2) from RStudio Education
* [Video: using RStudio](https://www.rstudio.com/resources/webinars/programming-part-1-writing-code-in-rstudio/)
* Our tools are stored in the form of an R package. This [video introduces writing packages in R](https://www.rstudio.com/resources/webinars/programming-part-3-package-writing-in-rstudio/).
* Many resources are linked at [https://www.rstudio.com/online-learning/](https://www.rstudio.com/online-learning/) -- R programming, R markdown, and Shiny may be useful to us in this project.


## Using GitHub with RStudio
We will use GitHub for version control on the tag tools software. There are plenty of resources online about using Git. You *can* use it via the command line, but for starters I suggest you access it via RStudio. Here are some tips and resources for getting started:

* [#1 Resource: Happy git with R](https://happygitwithr.com/)
* [Blog about RStudio and github integration](https://www.r-bloggers.com/rstudio-and-github/)
* [An introduction to Git and how to use it with RStudio](http://r-bio.github.io/intro-git-rstudio/)
* [Learn Git Branching](http://learngitbranching.js.org/) has a nice interactive tutorial that explains how git branches work.  This is more than you need to know to get started with git (especially if you are working in RStudio), but it helps clarify what git is actually doing and is very helpful when you get into tricky situations or want to roll back to old versions, etc.

## Creating packages in R
Our tagtools will be bundled together in an R "package". This requires a lot of specific documentation and formatting so that it meets the standards of CRAN, the organization that manages and distributes R packages to users. There is a great online reference that can help guide you through the process of creating (and adding to) an R package:

* http://r-pkgs.had.co.nz/