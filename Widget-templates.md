Since MunkiReport 5.3.1 it is possible and advised to configure widgets using the built-in widgets. You call the `viewWidget` function within a view and pass in an array with configuration options and a widget will be generated. 


At the moment there are three types of widgets available:

## Scrollbox widget

Use this widget to show a list of entries with counts. The scrollbox widget takes in the following properties:

| property | required | description 
|----------|----------|--------------
| type     | yes     |              

```php
<?php 

$this->viewWidget(
[
	"type" => "scrollbox",
	"widget_id" => "hardware-model-widget",
	"api_url" => "/module/machine/get_model_stats",
	"i18n_title" => 'machine.hardware_widget_title',
	"icon" => "fa-laptop",
	"listing_link" => "/show/listing/machine/hardware",
	"search_key" => "label",
]);
```