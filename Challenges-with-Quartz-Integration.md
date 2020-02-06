The Runway Quartz integration must support the following standard Quartz usecases (and doesn't):

# Tracking of Status (as reported by Quartz)

Tracking Job status in Quartz is accomplished by [implementing the JobListener interface](https://mkyong.com/java/quartz-joblistener-example/).

This is important because if a job misfires for any reason, our Runway database needs to be updated with the latest status.

The following Job statuses must be implemented:
* CANCELED
* FAILURE
* QUEUED
* RUNNING
* STOPPED
* SUCCESS
* WARNING

# Allowing for @DisableConcurrentExecution annotation

This interface, when added to a instance of a Quartz Job interface, will cause the job to either queue (or, if queue time expires, misfire). This is currently impossible to do, because Executable job does not actually implement Quartz's job interface.

# Bootstrapping of Runway session and execution context into a Quartz thread

When a Quartz job starts up, it executes in a thread which is managed by Quartz. This means that it is not executing within a Runway request. The job must know what user and dimension it wishes to execute under, as it is not adequate to always execute a job under a SYSTEM session. Additionally, because you cannot create an instance of a Runway class outside of a session, Runway's persistence scheduler class must also be created within this session.

# Capturing and handling of Exceptions

When a Quartz job runs, if an exception is thrown during execution that exception must be captured by our Runway scheduler code and a localized message must be stored on the JobHistory.