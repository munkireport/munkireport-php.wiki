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

This is the i18n string that should translate to the proper title for the listing.

## `table`

Table is a list that contains the fields that you want in your table. Table entries contain at least `column` and `i18n_header`

```php
"table" => [
    [
      "column" => "displays.type",
      "i18n_header" => "type",
      "formatter" => "displayTypeFormat",
      "filter" => "displayTypeFilter"
    ],
],
```

| key         | example               | Comment                                                                   |
|-------------|-----------------------|---------------------------------------------------------------------------|
| column      | machine.computer_name | database column, prefix with table name if it's ambiguous                 |
| i18n_header | listing.computername  | i18n identifier for the column                                            |
| formatter   | displayTypeFormat     | name of a js function to format the column, see [Formatters](#Formatters) |
| filter      | displayTypeFilter     | name of a js function to filter the column, see [Filters](#Filters)       |
| tab_link    | displays-tab          | which clienttab to link to when using the `clientDetail` formatter        |

## `js_link`

Optional link to a js file that contains Formatters or Filters.

```php
"js_link" => "module/appusage/js/format_appusage",
```

## `not_null_column`

Optional value that contains a column that should not be `NULL` in the result.

```php
"not_null_column" => "displays.vendor",
```

# Formatters

There are a couple of built-in formatters:

| formatter         | description                                                                        |
|-------------------|------------------------------------------------------------------------------------|
| clientDetail      | uses the `computer_name` and `serial_number` to create a link to the client detail |
| timestampToMoment | converts unix timestamp to moment                                                  |
| binaryYesNo       | converts a `1` or `0` to a localised `yes` or `no`                                 |
| fileSize          | converts bytes to human readable file size                                         |
| upperCase         | changes the column to uppercase                                                    |
