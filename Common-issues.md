Here's a list of common issues.

## Preflight error

If you see 

```OSError: [Errno 8] Exec format error```

in the output of a munkirun, you may have a blank line in front of the php opening tag ```<?php``` in config.php
or a php closing tag in config.php. To remedy: delete the blank line or remove the closing tag ```?>```