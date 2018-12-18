Munkireport [v4.0.0 and up] comes with a default dashboard that can be overridden with a custom layout using a `YAML` file. You can also add more dashboards with different layouts, names and keyboard shortcuts (hotkey).

To change the default dashboard, simply add a file called `default.yml` to the `local/dashboards` directory. You can use the following `YAML` template as starting point:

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
## More Dashboards

You can configure as many dashboards as you want! Just name the files `some_name.yml` and put them in the `local/dashboards` directory.


## `DASHBOARD_SEARCH_PATHS`

If you need to, you can tell MunkiReport to use multiple locations to search for dashboard files:

```
DASHBOARD_SEARCH_PATHS=/path/to/dashboard/directory1, /path/to/dashboard/directory2
```

## Alternative Dashboard template [UNTESTED]

If you want a different dashboard template, you can switch it over by setting the `DASHBOARD_TEMPLATE` environment variable.