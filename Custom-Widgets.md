As of munkireport 2.12, you can add custom widgets to your munkireport app. The only thing you need to do is to create the correct folder structure and let Munkireport know where it is.

First create a folder structure:

```sh
cd /your/munkireport/directory
mkdir -p custom/views/widgets
```

Second, edit config.php and add the path to the folder (which can be a relative or absolute path)

```php
$conf['custom_folder'] = '/path/to/munkireport/custom/';
```
or
```php
$conf['custom_folder'] = '../custom/';
```

Done!

## Example custom widget: Clock

Every dashboard needs a clock, there is no clock widget yet, so we're going to create one.

First, create the widget file (widgets need to end with `_widget.php` so munkireport can find them).

```sh
touch custom/views/widgets/clock_widget.php
```

With your favourite text editor, paste the following code into the file:

```php
<div class="col-md-4">

	<div class="panel panel-default" id="clock-widget" style="min-height:138px">

		<div class="panel-body">
			
			<h1 style="text-align: center; font-size: 60px;"></h1>

		</div>

	</div><!-- /panel -->

</div><!-- /col-lg-4 -->

<script>
$(document).on('appReady', function(e, lang) {
	
	var delay = 60; // seconds
	var refresh = function(){

		$('#clock-widget .panel-body h1')
			.empty()
			.text(moment().format('LTS'))

		setTimeout(refresh, 1000);
	}

	refresh();
	
});
</script>
```

Now, we just need to add the clock to the dashboard. Create a file called `default.yml` and place it in `local/dashboards`. Then add the following content:

```yaml
display_name: My Awesome Dashboard
hotkey: d
row1:
    client:
    messages:
row2:
    new_clients:
    pending_apple:
    pending_munki:
row3:
    munki:
    disk_report:
    clock:
```

And we should see a nice clock in the bottom right corner.

![Dashboard with Clock](https://github.com/munkireport/munkireport-php/wiki/assets/pics/clock.png)
