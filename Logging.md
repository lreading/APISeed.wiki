Logging is handled by two different types of loggers: ELMAH and log4net.

#ELMAH
Logs by sending emails and logs to a database.  Captures all unhandled exceptions (including httpexceptions) and can be manually raised.
// TODO

____
#log4net
log4net is used when there is a possibility that there is something wrong with the network or connection to the database.  This writes directly to a file (<approot>/log.txt by default).
// TODO