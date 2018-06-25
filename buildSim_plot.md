
# BuildSim Plot
- [Introduction](#resultsclass)
- [hourly_data_retrieve](#hourlydataplot)
- [html_table_test](#htmltable)
- [zone_load_test](#zoneload)
- [monte_carlo_test](#montecarlo)

<a name="introduction"></a>
## Introduction
BuildSim Plot is a project that encourages creative thinkings in use of python plot packages for better communications and collaborations. The project will soon be released to the public. Many initial scripts are included in the [test folder](https://github.com/weilix88/buildsimhub_python_api/tree/master/buildsimplot).
This page shows a few selected workflow and the plots.

<a name="hourlydataplot"></a>
## hourly_data_retrieve
The [hourly_data_retrieve](https://github.com/weilix88/buildsimhub_python_api/blob/master/buildsimplot/hourly_data_plot.py) presents how to retrieve the hourly data.
The post-processing method `BuildSimHubAPI.postprocess.HourlyPlot()` reform the hourly data into pandas database. Two plots available:
```python
hourly_plot = BuildSimHubAPI.postprocess.HourlyPlot(hourly_data, 'Zone Mean Air Dewpoint Temperature:SPACE3-1')
hourly_plot.heat_map_plot()
```
![heat_map](https://imgur.com/g2JBeCC.png)
Play with a [heat map](https://codepen.io/weili-xu/pen/VxByOP).

Another plot is line chart:
```python
hourly_plot.line_chart_plot()
```
![line chart](https://imgur.com/wdrCtDq.png)
Play with a [line plot](https://codepen.io/weili-xu/pen/YLOwLw).

The line chart is also available for multiple variables - with the constraint that only two units (e.g., C and Watts)
```python
variable_data = results.hourly_data('Heating Coil Heating Rate:SPACE1-1 ZONE COIL')
hourly_plot = pp.HourlyPlot(variable_data, 'Heating Coil Heating Rate:SPACE1-1 ZONE COIL')

# add another variable
variable_data = results.hourly_data('Site Outdoor Air Drybulb Temperature:Environment')
hourly_plot.add_column(variable_data, 'Site Outdoor Air Drybulb Temperature:Environment')
hourly_plot.line_chart_plot()
```
![two line variables](https://imgur.com/2TMzUeA.png)

<a name="htmltable"></a>
## html_table_test
The [html_table_test](https://github.com/weilix88/buildsimhub_python_api/blob/master/buildsimplot/html_table_plot.py) is one example that demonstrates how to extract a specific table from the HTML output and how to plot the table.
In this example, we will extract the `End Uses` table under the `Annual Building Utility Performance Summary` report and plot the energy end uses.

Firstly, we need to get the model's result object.
```python
import BuildSimHubAPI as bshapi  
import BuildSimHubAPI.postprocess as pp

# initialize the client  
bsh = bshapi.BuildSimHubAPIClient()  
results = bsh.model_results(project_api_key, model_api_key)
```

Then, let's get the HTML table:
```python
table_data = results.html_table('Annual Building Utility Performance Summary', 'End Uses')
data = pp.HTMLTable(table_data)
```
### - table_bar_chart_plot(orientation, skip_rows, skip_cols, title, image_name)
```python
data.table_bar_chart_plot(orientation='row', skip_rows=['Total End Uses'], skip_cols=['Water'],title='End Uses', image_name='bar_table')
```
![EndUse_Table_Row](https://imgur.com/xI1oEa9.png)

The `orientation` parameter controls the legend and X-axis. If it is `row`, then the legend will use row's header. If the `orientation = 'column'`, the legend and X-axis will exchange.
```python
data.table_bar_chart_plot(orientation='column', skip_rows=['Total End Uses'], skip_cols=['Water'], title='End Uses', image_name='bar_table')
```
![EndUse_Table_Column](https://imgur.com/EIruuZl.png)

`Skip_rows` will skip plot the data from some rows. In this example, we skip the `Total End Uses` row because we do not want to plot it with the rest of the data.

###  -table_pie_chart_plot(orientation, skip_rows, skip_cols, title, image_name)
```python
data.table_pie_chart_plot(orientation='column', skip_rows=['Total End Uses'], title='End Uses', image_name='pie_table')
```
![Pie_Table_Column](https://imgur.com/XyMm7MG.png)
Again, we can also reverse the plot:
```python
data.table_pie_chart_plot(orientation='row', skip_rows=['Total End Uses'], title='End Uses', image_name='pie_table')
```
![Pie_Table_Row](https://imgur.com/jsSHE5D.png)

<a name="zoneload"></a>
## zone_load_test
[Zone loads](https://github.com/weilix88/buildsimhub_python_api/blob/master/buildsimplot/zone_load_plot.py) are critical information for the design team. Having visuals help the team communicate better and collaborate more effectively.
Assume we have the results object returned.
```python
import BuildSimHubAPI.postprocess as pp

zone_load_data = results.zone_load()
zone_level_load = pp.ZoneLoad(zone_load_data)
# Let's plot! and we are going to plot the load density
zone_level_load.load_bar_chart_plot('density')
```

![zone_load_test](https://imgur.com/30daHaT.png)

### Zone load components
```python
one_zone_load_data = results.zone_load('SPACE1-1')
one_zone_load = pp.OneZoneLoad(one_zone_load_data)
one_zone_load.load_component_plot('cooling')
```
![Load_component](https://imgur.com/HQg2mRj.png)

```python
one_zone_load.load_type_plot('cooling')
```
![load_type](https://imgur.com/sd5zJyB.png)

<a name="montecarlo"></a>
## monte_carlo_test
[monte_carlo_test](https://github.com/weilix88/buildsimhub_python_api/blob/master/buildsimplot/monte_carlo_plot.py) shows the example of the possible plot for parametric study.
Assume we just conducted a 200 simulations using Monte Carlo approach.
```python
  
import BuildSimHubAPI as bshapi  
import BuildSimHubAPI.postprocess as pp  
  
project_api_key = "f98aadb3-254f-428d-a321-82a6e4b9424c"  
model_api_key = 'aa09eabf-693f-4437-88cc-a522a25fba01'

bsh = bshapi.BuildSimHubAPIClient()
results = bsh.parametric_Results(project_api_key, model_api_key)

# We will get the net site eui as value
net_eui = results.net_site_eui()
#  and now, we will post-process the net_eui
param_plot = pp.ParametricPlot(net_eui)
```
Now, let's start the plot!
```python
param_plot.parallel_coordinate_plot()
```
![Parallel_Coordinate_Plot](https://imgur.com/It5VrIr.png)
This looks a bit messy. But we can investigate one variable, ChillerCOP?
```python
param_plot.parallel_coordinate_plot('ChillerCOP')
```
![Chiller](https://imgur.com/vIAXE8B.png)
Play with a [parallel coordinate chart](https://codepen.io/weili-xu/pen/rvrJBB)

So it looks better now! We can investigate other variables by changing the `investigate` parameter in the `parallel_coordinate_plot` method.

In addition, we can also do scatter plot.
```python
param_plot.scatter_chart_plot()
```

![Scatter plot](https://imgur.com/MDrZ2np.png)