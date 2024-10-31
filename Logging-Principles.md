## Log Levels

- *Critical*
  - used for errors that the application cannot recover from, requiring a restart
  - not common in our solution
- *Error*
  - used for errors that indicate an issue the team needs to address
  - e.g. uncaught exceptions, missing/invalid configuration settings, database connection problems
- *Warning*
  - used for errors and responses that ***might*** indicate an issue the team needs to address
  - e.g. unsuccessful responses from partners, database concurrency exceptions
- *Information*
  - used for application startup messages and limited information about individual requests
  - e.g. single message summarizing the results of a request
- *Debug*
  - used for major steps and decisions taken within a request
  - e.g. request to partners, database operations
- *Trace*
  - used for detailed information about particular methods and parameter values
  - not generally useful to commit, as this log level is not enabled by default, and we shouldn't need this level of detail outside local development

### Environments

By default, local development and the dev environment are set to log everything at *Debug* level and above, while the test and prod environments are set to log everything at *Information* level and above.