The Runway Quartz integration must support the following standard Quartz usecases (and doesn't):

# Tracking of Job Status (as reported by Quartz)

Tracking Job status in Quartz is accomplished by [registering a listener with the scheduler](https://www.quartz-scheduler.net/documentation/quartz-2.x/tutorial/trigger-and-job-listeners.html).

The following Job statuses must be implemented:
* CANCELED
    * Maps to JobListener.jobExecutionVetoed (TODO : Does this also execute on Job misfires?)
* FAILURE
    * Indicates that the job throw an exception during execution (TODO : How to listen to Quartz exceptions?)
* QUEUED
    * TODO
* RUNNING
* STOPPED
    * [ISchedulerListener.paused](https://www.quartz-scheduler.net/documentation/quartz-2.x/tutorial/scheduler-listeners.html). Can also consider adding Resumed
* SUCCESS
* WARNING

It is important to get the Job status directly from Quartz as there are many events which may occur within Quartz which may cause a Job to not be within a given state that we may otherwise expect.

# Job Queueing

Job queueing in Quartz can be implemented in a few different ways.

1. Using a @DisableConcurrentException (covered in the next section)
2. By setting the `org.quartz.threadPool.threadCount` property in quartz.properties. When this property is set, it will limit the maximum number of jobs which can be running at the same time.

If a JobDetail is triggered or otherwise scheduled to be run and cannot, due to one of the conditions above, the trigger is said to have MisFired. Quartz provides a TriggerListener interface, which supplies a `triggerMisfired` listener, however a job being queued and a trigger misfiring are not a 1 to 1 mapping. This can happen, for example, if a trigger misfired, and then elapsed the schedulers 'misfire threshold'.

# Resuming of Scheduler state upon Server Bootup

Quartz has some behavior which must be resumed when the server boots up. Things like resuming of triggers which have misfired. For our purposes, this means that if a job was running when the server shutdown, it should probably be restarted.

# Persistence of Metadata driven attributes

Quartz supports database persistence out of the box, however it requires 

# Allowing for @DisableConcurrentExecution annotation

This interface, when added to a instance of a Quartz Job interface, will cause the job to either queue (or, if queue time expires, misfire). This is currently impossible to do, because Executable job does not actually implement Quartz's job interface.

# Bootstrapping of Runway session and execution context into a Quartz thread

When a Quartz job starts up, it executes in a thread which is managed by Quartz. This means that it is not executing within a Runway request. The job must know what user and dimension it wishes to execute under, as it is not adequate to always execute a job under a SYSTEM session. Additionally, because you cannot create an instance of a Runway class outside of a session, Runway's persistence scheduler class must also be created within this session.

# Capturing and handling of Exceptions

When a Quartz job runs, if an exception is thrown during execution that exception must be captured by our Runway scheduler code and a localized message must be stored on the JobHistory. Quartz only supports throwing of JobExecutionException from the execute method, and does not support listening for errors of jobs.