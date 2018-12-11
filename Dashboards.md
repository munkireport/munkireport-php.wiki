Munkireport [v3.4.0 and up] comes with a default dashboard that can be overridden with a custom layout using a yaml file.

To change the dashboard, simply add a file called `default.yml` to the `dashboards` directory in the root of the project. The YAML file should consist of dictionaries containing lists of widgets.
The names of the dictionary items are arbitrary but have to be unique (we're using row[n]).

```yaml
display_name: My Awesome Dashboard
hotkey: q
row1:
    - client
    - messages
row2:
    - new_clients
    - pending_apple
    - pending_munki
row3:
    - munki
    - disk_report
    - uptime
```

## External dashboards

If you want to store your dashboards outside the project, you can set the `DASHBOARD_SEARCH_PATHS` environment variable to point to one or more directories containing the dashboard YAML files:

```
DASHBOARD_SEARCH_PATHS=/path/to/dashboard/directory1, /path/to/dashboard/directory2
```

## More Dashboards

In the future you will be able to configure multiple dashboards.

## Alternative Dashboard template [UNTESTED]

If you want a different dashboard template, you can switch it over by setting the `DASHBOARD_TEMPLATE` environment variable.