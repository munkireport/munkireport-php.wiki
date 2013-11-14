
## Model

* $this->rs['col'] = 0; // Results in INTEGER
* $this->rs['col'] = 1.2; // Results in REAL
* $this->rs['col'] = ''; // Results in VARCHAR(255)
* $this->rs['col'] = array(); // Results in BLOB

You can override the creation of a column: add the column name to the $this->rt array and set the column create string. Take care to use a database agnostic string.