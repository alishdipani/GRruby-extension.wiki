# Working

![Flow Diagram](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki%20Resources/GRRuby_FlowDiagram.png)

Figure is the class that a user instantiates this is where all the plotting take place. An instance contains the state of the figure. GR framework is used as the artist layer which does all the plotting on the figure. GR is also the backend.  
  
GR artist layer functions are implemented in C language, we wrap the functions to ruby classes which have the call method which executes the GR function when the Object of the ruby class is called.  
Each of these ruby classes are called tasks which represents that they perform a task, for example ClearWorkspace performs the task of cleaning the workspace.  
  
Now, every plot in the figure is a subplot. It is Subplot(1,1,1) by default. So, figure has objects of subplot, each subplot is of type bar plot or line plot etc. These plots are defined in the Plots module which is submodule of Scripting module, the Plots module has a submodule named BasePlots which defines the two bases of plots, LazyBase and RobustBase.  
Lazy base is for plots which are dependent on state of the figure, for example a bar graph depends on the location of axes. Every lazy plot has a unique call function rather than inheriting it from LazyBase. In LazyPlots the instances of GR Function Classes are called as soon as they are instantiated. This all is done in the call function.  
Robust base is for plots which are which are independent of the state of the Figure. For example: A scatter plot is independent of the location of axes. Plots which are Sub classes of RobustBase append the instances of GR function classes to tasks when initialized. These instances are called via the call method defined in RobustBase.  
  
So, each subplot which is of type bar plot or scatter plots etc. inherits a base. Now, each subplot is just a collection of some tasks, so it has a task list which stores the tasks to be performed i.e. the Task objects, for example Scatter plot has tasks SetMarkerColorIndex which sets the color of the marker, SetMarkerSize which sets the size of the marker, SetMarkerType which sets the type of the marker and Polymarker which marks the marker of defined color, size and style.  
  
Figure is collection of such subplots and so Figure has a subplot list which stores the subplot objects.

![Tasks](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki%20Resources/GRRuby_tasks.png)

These tasks are just stored in the lists and are not performed (i.e. called) until the user asks to view or save the figure i.e. when the user calls view or save (which are tasks themselves) the tasks are performed (i.e. called) and the figure is plotted. This is done by using the Module Plotspace.  
When the figure calls the task view or save, these tasks call the Plotspace Object and the state of figure is copied to the Plotspace Object and this Object starts executing( or performing) i.e. calling tasks from task list of each subplot in subplot list and the figure is plotted and viewed or saved.  
  
# Example  

Example Code : 

```ruby
require_relative '../../lib/grruby' #Including the library

#Defining the data
x1 = [1, 2, 3, 4, 5] 
y1 = [10, 20, 30, 40, 50]
x2 = [2, 4, 16]
y2 = [10, 20, -40]
values = [0, 24, -12, 48]
bars_data = [[12, 4, 53, 24],
              [4, 34, 8, 25],
              [20, 9, 31, 2],
              [56, 12, 84, 30]]
open = [10, 15, 24, 18]
high = [20, 25, 30, 18]
low = [5, 13, 15, 3]
close = [15, 24, 18, 4]

a = Rubyplot::Figure.new # Initializing new Figure Object a
a.subplot!(2, 2, 1)
a.line! x1, y1, marker_size: 1 # 
a.scatter! x2, y2
a.subplot!(2, 2, 2)
a.bar! values, bar_color: :orange, bar_gap: 1
a.subplot!(2, 1, 2)
a.clear!
a.scatter! x2, y2
a.view
a.clear_figure!
a.line! x1, y1, line_color: :red, line_type: :dashed
a.view
```

Code is stored in : GRRruby-extension/examples/Wiki_example.rb

