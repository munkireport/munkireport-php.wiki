To create a widget, you'll need to have some knowledge of how to compose a database query.



`SELECT computer_name, pendinginstalls, machine.serial_number FROM machine LEFT JOIN munkireport USING(serial_number) WHERE pendinginstalls > 0 ORDER BY pendinginstalls DESC;`
