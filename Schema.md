The schema folder in the DataLayer project contains a class to hold all schema update scripts, along with a class to check the current database's version and run whatever updates are necessary.

*This pattern may not be effective for projects with a large number of contributors*
It does, however, ensure that the database code is always in sync with the application code

// TODO