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

a.subplot!(2, 2, 1) # Initializing a new subplot, the figure is divided into 2 rows and 2 columns and index 1 is chosen as the active subplot and this active subplot is pushed to the subplot list

a.line! x1, y1, marker_size: 1 # Tasks for line plot is pushed into the task list of subplot(2,2,1)

a.scatter! x2, y2  # Tasks for scatter plot is pushed into the task list of subplot(2,2,1)

a.subplot!(2, 2, 2) # Initializing a new subplot, the figure is divided into 2 rows and 2 columns and index 2 is chosen as the active subplot and this active subplot is pushed to the subplot list

a.bar! values, bar_color: :orange, bar_gap: 1 # Tasks for scatter plot is pushed into the task list of subplot(2,2,2)

a.subplot!(2, 1, 2) # Initializing a new subplot, the figure is divided into 2 rows and 1 column and index 2 is chosen as the active subplot and this active subplot is pushed to the subplot list

a.clear! # Clear Task is pushed onto the task list of subplot(2,1,2)

a.scatter! x2, y2 # Tasks for scatter plot is pushed into the task list of subplot(2,1,2)

a.view # view function of plotspace is called, the state of figure is copied to the plotsapce object and it starts calling tasks from the task list of every subplot from subplot list. After calling all tasks it views the figure

a.clear_figure! # Figure is cleared

a.line! x1, y1, line_color: :red, line_type: :dashed # Since, now the figure has no subplots defined, this plot is treated as a subplot with identity(1,1,1) which is default when no subplots are defined
 
a.view # view function of plotspace is called, the state of figure is copied to the plotsapce object and it starts calling tasks from the task list of every subplot from subplot list. After calling all tasks it views the figure
```

Code is stored in : GRRruby-extension/examples/Wiki_example.rb