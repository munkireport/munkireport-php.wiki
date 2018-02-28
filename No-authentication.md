If you want to deploy munkireport without authentication (because you run your own authentication method), add the following line to config.php
`$conf['auth']['auth_noauth'] = array();`