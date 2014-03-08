## Model

The model is a representation of a database table.

The $this->rs array contains the fields of a particular table, it will initialise the database based on the initial value:

* $this->rs['col'] = 0; // Results in INTEGER
* $this->rs['col'] = 1.2; // Results in REAL
* $this->rs['col'] = ''; // Results in VARCHAR(255)
* $this->rs['col'] = array(); // Results in BLOB

You can override the creation of a field: add the field name to the $this->rt array and set the field create string. Take care to use a database agnostic string.