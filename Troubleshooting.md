# Troubleshooting

In case there are any issues, please feel free to contact me on: sebastian@raubach.co.uk

Additionally, here is some information that might help in some scenarios:

## Location of database
The configuration file as well as the SQLite database are located under `<user.home>/.baz`.
Depending on your operating system, the exact location of `<user.home>` may vary. Here are some examples of where you might want to look:

- Windows: Type `%userprofile%` into the address bar in the Windows Explorer.
- Linux: Navigate to `~`

The database file is called `timesheetinator.db`. Advanced users can try and investigate the content of this file. Renaming the file will force Timesheetinator to create a new (empty) file when you run it next.

In any case, make sure to take a backup before interacting with the file and also make sure that Timesheetinator is not running.