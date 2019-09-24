The summary page is configurable by setting

`CLIENT_DETAIL_WIDGETS="machine_info_1, machine_info_2, comment_detail, hardware_detail, software_detail, storage_detail, *"`

`*` means fill up with leftover widgets, if you leave the `*` out no other widgets are shown. Widgets are automatically distributed on the page.

**Mind that only widgets of enabled modules are now shown.**

**Note**: Identifiers for the available client summary widgets can be found in the `provides.php` files of the modules, which is not very convenient.