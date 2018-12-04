## Where's the data?

Data is stored in a database. Munkireport is database agnostic, which means that you could store the data in a variety of database engines (MySQL or Sqlite). The database consists of tables, each with their own set of data.
All tables in Munkireport are created using a model. Models live either in /app/models or are available as /module/module_name/module_name_model.php If you inspect the model file, you can figure out what the name of the table is, and which columns are available.

## Combining tables

Sometimes you need information that is stored in different tables. You can use JOIN to concatenate information from different tables.

## SQLite

### Setup

### Configuration

### Troubleshooting

## MySQL

### Setup

### Configuration

### Troubleshooting