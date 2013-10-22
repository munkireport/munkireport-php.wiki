To create a widget, you'll need to have some knowledge of how to compose a database query and how to render the results in html.

## The query
So, to get all the machines that have pending installs in a widget, we use the following sql query:

```sql
SELECT  machine.computer_name, munkireport.pendinginstalls, machine.serial_number 
FROM machine LEFT JOIN munkireport USING(serial_number) 
WHERE pendinginstalls > 0 ORDER BY pendinginstalls DESC;
```
You can test this query against your munkireport database to see if it gives you the desired results.

## The view

Layout is done with [bootstrap](http://getbootstrap.com), which is a web framework.
Widgets are made with a couple of nested divs:

```html
<div class="col-lg-4">
    <div class="panel panel-default">
        <div class="panel-heading">
            <h3 class="panel-title">Widget title</h3>
        </div>
        <div class="list-group scroll-box">
        <!-- we need to put the list here -->
        </div>
    </div><!-- /panel -->
</div><!-- /col -->
```

* The first div determines the width of the widget. `class="col-lg-4"` means that the widget takes up 4 columns (out of 12) on a large screen.
* The next div creates a panel (see http://getbootstrap.com/components/#panels)
* Inside the panel there's a heading and a list-group (the scroll-box is a munkireport addition)


