June 2013
Kyle Fischer & Jason Keller, based largely off of Jeff Bush’s Python tutorial

The class will be over 2 days (~2-3 hour session each)
perhaps a pre-class questionnaire would be useful for skipping the 1st day


## Day 1 syllabus
### Basics: Syntax, handling and plotting data
IDE overview / path
how far into path do we go? rightclick->add path? editing pathdef.m?
code folding & ‘sections’
basics
syntax
variable naming
iLikeCamelCase=1;
commenting
math stuff
linear indexing (maybe better with matrices / arrays)
indexing at 1 is weird
semicolons and output
boolean / find?
for/if/while, etc
break vs return vs continue (? not that necessary? sometimes useful...)
arrays, cells, structures
handling matrices (using image processing, indexing neuro movie)
plotting
sublots, plot types (scatter, bar, surf...)
using the plot editor (and producing code with it)
exporting figures in different formats
movies (?)
graphics (image processing?)
help
debugging/step/try-catch?
common errors - particularly dealing with cell arrays
saving files - MAT files, data input with CSV read, txt files
functions / differences between “global” variables?
ex. reading in data from EM sections and making a movie
preallocation / vectorization / tic toc / Profiler (maybe day 2)
Outputting to monitor slows you down!
Data conversion (ex. uint8(mydata))
read/writing text documents (dlmread, csvread, regexp)
possible “challenge”:
how fast can you make it? how short can you make it? how little memory can you use? start with bad code that does something interesting, see if it could be made faster
plotting data: how many different ways can you visualize this? (maybe use plot editor here)
small groups create functions to be part of a larger script to solve some epic awesome problem (currently undefined, but we would provide a detailed framework of inputs and outputs for modules, JeB-style)


## Day 2 syllabus
### Advanced & neuro programming
GUI / guide / user input
advanced figures (handles)
exporting to vector formats, image vs. imshow
mex / compiler
data conversion / memory
classes (see SpikeInfer or Phil GLM example) and OOP in matlab
maybe make entire Day 2 example script a class that will be modified…
parallel GPU processing? (ex. parfor)
MATLAB Central
Linear Algebra?
possible “challenges”:
- cell counter (GUI, image processing, matrices, user input, etc)
ex. go through all thresholds and compute correlation values with binary & original greyscale images – should get peak
- izkhevich? some sort of modeling (math and neuro stuff....)
use 2-parameter dynamical model w/ Euler method
- spike sorting (maybe use Chronux or MatClust, etc)
- movie making? 


## To do:
Talk to Bill about Boot Camp advertising
Week after Boot Camp, need to reserve room w/ MATLAB computers (York Hall 2nd floor)
How many computers do we have?
GitHub for useful MATLAB functions
Talk to Erin about pizza and beer
LU other tutorials & provide links to good ones
