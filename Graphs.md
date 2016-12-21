All graphs in munkireport are drawn using the d3.js graphing framework.

## Default Color

The default color of all graphs is `steelBlue`, but you can easily change the default color of all graphs by adding this line to your [custom.js](https://github.com/munkireport/munkireport-php/wiki/Customize-the-interface) file:

<code js>
mr.graph.barColor = ['IndianRed'];
</code>


### Widget specific color

Apart from setting the color for all graphs, you can specify the color of a specific widget:

<code js>
mr.graph['hardware-age-widget'] = {barColor: ['IndianRed']};
</code>

The following widgets can be customized:

* network-vlan-widget
* hardware-type-widget
* memory-widget
* os-widget
* hardware-age-widget

### Color ranges

If you like to use color ranges instead of single colors, you can use one of the built-in color scales of d3.js (`category10`, `category20`, `category20b`, and `category20c`):

<code js>
mr.graph.barColor = d3.scale.category10().range();
</code>

See also https://github.com/d3/d3-3.x-api-reference/blob/master/Ordinal-Scales.md#categorical-colors

You can also define your own color ranges:

<code js>
mr.graph.barColor = ['#1f77b4', '#9467bd', '#e377c2', '#17becf'];
</code>

The same works for specific widgets:

<code js>
mr.graph['hardware-age-widget'] = {barColor: d3.scale.category20().range()};
</code>
