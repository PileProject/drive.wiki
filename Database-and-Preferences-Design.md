In status quo, this application uses SQLite database and SharedPreferences to keep program data and preferences respectively.

# Database

## Design
You can see the detail of database design at [this document](http://bit.ly/pile-drive-database-design).

## Library
We have been using Yahoo's [SquiDB](https://github.com/yahoo/squidb) to manage program data.

# Preferences

## Design
You can see the detail of preferences design at [this document](http://bit.ly/pile-drive-preferences-design).

## Library
We have been planning to use [KVS Schema](https://github.com/rejasupotaro/kvs-schema) in order to keep each preference in a proper XML file.