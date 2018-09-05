# Example Code

```ruby
require_relative '../../lib/grruby'
x1 = [1, 2, 3, 4, 5]
y1 = [10, 20, 30, 40, 50]
x2 = [2, 4, 16]
y2 = [10, 20, -40]
values = [0, 24, -12, 48]
a = Rubyplot::Figure.new
a.subplot!(2, 2, 1)
a.line! x1, y1, marker_size: 1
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
Code is present in : GRRruby-extension/examples/Wiki_example.rb

# Explanation 

```ruby
require_relative '../../lib/grruby' #Including the library
```
```ruby
#Defining the data
x1 = [1, 2, 3, 4, 5] 
y1 = [10, 20, 30, 40, 50]
x2 = [2, 4, 16]
y2 = [10, 20, -40]
values = [0, 24, -12, 48]
```
```ruby
a = Rubyplot::Figure.new # Initializing new Figure Object a
```
![Image 1](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_1.png)
```ruby
a.subplot!(2, 2, 1) # Initializing a new subplot, the figure is divided into 2 rows and 2 columns and index 1 is chosen as the active subplot and this active subplot is pushed to the subplot list
````
![Image 2](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_2.png)
```ruby
a.line! x1, y1, marker_size: 1 # Tasks for line plot is pushed into the task list of subplot(2,2,1)
```
![Image 3](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_3.png)
```ruby
a.scatter! x2, y2  # Tasks for scatter plot is pushed into the task list of subplot(2,2,1)
```
![Image 4](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_4.png)
```ruby
a.subplot!(2, 2, 2) # Initializing a new subplot, the figure is divided into 2 rows and 2 columns and index 2 is chosen as the active subplot and this active subplot is pushed to the subplot list
```
![Image 5](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_5.png)
```ruby
a.bar! values, bar_color: :orange, bar_gap: 1 # Tasks for scatter plot are instantiated and directly called because it is inherited from Lazy base i.e. it is a lazy plot
```
![Image 5](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_5.png)
```ruby
a.subplot!(2, 1, 2) # Initializing a new subplot, the figure is divided into 2 rows and 1 column and index 2 is chosen as the active subplot and this active subplot is pushed to the subplot list
```
![Image 6](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_6.png)
```ruby
a.clear! # calls the clear function of the subplot(2,1,2) object and clears the task list of the object
# Here, since the subplot object is initialized just before clear, it has no effect as the task list is empty
```
```ruby
a.scatter! x2, y2 # Tasks for scatter plot is pushed into the task list of subplot(2,1,2)
```
![Image 7](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_7.png)
```ruby
a.view # view function of plotspace is called, the state of figure is copied to the plotsapce object and it starts calling tasks from the task list of every subplot from subplot list. After calling all tasks it views the figure
```
![Output 1](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Output_1.bmp)
```ruby
a.clear_figure! # Figure is cleared
```
![Image 1](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_1.png)
```ruby
a.line! x1, y1, line_color: :red, line_type: :dashed # Since, now the figure has no subplots defined, this plot is treated as a subplot with identity(1,1,1) which is default when no subplots are defined. This subplot is pushed into the subplot list and the tasks of line plot are pushed into the task list.
```
![Image 8](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Wiki_example_img_8.png)
```ruby
a.view # view function of plotspace is called, the state of figure is copied to the plotsapce object and it starts calling tasks from the task list of every subplot from subplot list. After calling all tasks it views the figure
```
![Output 2](https://github.com/alishdipani/GRruby-extension/blob/master/Wiki_Resources/Output_2.bmp)