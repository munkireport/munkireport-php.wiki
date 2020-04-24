Converting modules to a YAML format will make things more portable and hopefully more secure. It will also lower the barrier for the creation of simple modules without the need for a deep understanding of php/javascript.

## `provides.php` to `provides.yml`

Original php file:

```php

<?php

return [
    'client_tabs' => [
        'MODULE-tab' => ['view' => 'MODULE_tab', 'i18n' => 'MODULE.title'],
    ],
    'listings' => [
        'MODULE' => ['view' => 'MODULE_listing', 'i18n' => 'MODULE.listing.title'],
    ],
    'widgets' => [
        'MODULE' => ['view' => 'MODULE_widget'],
    ],
    'reports' => [
        'MODULE' => ['view' => 'MODULE_report', 'i18n' => 'MODULE.report.title'],
    ],
];
```

New YAML style:

```yaml
client_tabs:
    MODULE-tab:
        view: MODULE_tab
        i18n: MODULE.title
listings:
    MODULE:
        view: MODULE_listing
        i18n: MODULE.listing.title
widgets:
    MODULE:
        view: MODULE_widget
reports:
    MODULE:
        view: MODULE_report
        i18n: MODULE.report.title
```