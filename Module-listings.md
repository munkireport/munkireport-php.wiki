As of MunkiReport v4.2 there is a new way of creating listings. Instead of creating a page with html snippets, you only provide a data structure and MunkiReport will build the listing view based on that structure.

Below you see a simplified example of a listing view:

```php
<?php 

$this->view('listings/default',
[
  "i18n_title" => 'appusage.appusagereport',
  "not_null_column" => "app_name",
  "js_link" => "module/appusage/js/format_appusage",
  "table" => [
    [
      "column" => "machine.computer_name",
      "i18n_header" => "listing.computername",
      "formatter" => "clientDetail",
      "tab_link" => "appusage-tab",
    ],
    [
      "column" => "reportdata.serial_number",
      "i18n_header" => "serial",
    ],
  ]
]);
```

## `i18n_title`

This is the i18n string that should translate the proper title for the listing.

## `table`

Table is a list that contains the fields that you want in your table. Table entries contain at least `column` and `i18n_header`

```php
    [
      "column" => "machine.computer_name",
      "i18n_header" => "listing.computername",
      "formatter" => "clientDetail",
      "tab_link" => "appusage-tab",
    ],
```


