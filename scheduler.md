APScheduler has four kinds of components:

- triggers
- job stores
- executors
- schedulers

__Triggers__ contain the scheduling logic. __Each job has its own trigger__ which determines when the job should be run next. Beyond their initial configuration, __triggers are completely stateless__.

_From what  gather is , each of the time slot mentioned in ReadMe.md file - it would constitute the trigger. For every time station we have earmarked it would have to do multiple jobs on it. Jobs that are related to turning ON/OFF all the aquarium assisting devices_

__Job stores__ house the scheduled jobs. The default job store simply keeps the jobs in memory, but others store them in various kinds of databases.

_Job stored would correspond to the activity of changing the state of the aquarium assisting devices_

__Executors__ are what handle the running of the jobs. They do this typically by submitting the designated __callable in a job to a thread or process pool__. When the job is done, __the executor notifies the scheduler which then emits an appropriate event.__

You typically have only one __scheduler__ running in your application. The application developer doesn’t normally deal with the job stores, executors or triggers directly. Instead, the scheduler provides the proper interface to handle all those.Configuring the job stores and executors is done through the scheduler, as is adding, modifying and removing jobs.

_This theory is good to know, while a takeaway is that from the API standpoint we have to deal with only the `Scheduler` and nothing more. Composition of `Triggers, Job Stores and Executors` inside the scheduler is kind of a boon for programmers._

#### Choosing the right scheduler :


Your choice of scheduler depends mostly on your programming environment and what you’ll be using APScheduler for.

1. BlockingScheduler: use when the scheduler is the only thing running in your process
2. __BackgroundScheduler__: use when you’re not using any of the frameworks below, and want the 3. scheduler to run in the background inside your application
3. AsyncIOScheduler: use if your application uses the asyncio module
4. GeventScheduler: use if your application uses gevent
5. TornadoScheduler: use if you’re building a Tornado application
6. TwistedScheduler: use if you’re building a Twisted application
7. QtScheduler: use if you’re building a Qt application

_From the description of each of the available scheduler ,  we might suit ourselves with a `BackgroundScheduler`. We want a non interferring scheduler that has a threadspace of its own only to pull up / down the RPi GPIO timely_

To pick the appropriate job store, you need to determine whether you need job persistence or not. If you always recreate your jobs at the start of your application, then you can probably go with the default (MemoryJobStore). But if you need your jobs to persist over scheduler restarts or application crashes, then your choice usually boils down to what tools are used in your programming

Likewise, the choice of executors is usually made for you if you use one of the frameworks above. Otherwise, the default ThreadPoolExecutor should be good enough for most purposes. If your workload involves CPU intensive operations, you should consider using ProcessPoolExecutor instead to make use of multiple CPU cores. You could even use both at once, adding the process pool executor as a secondary executor.

When you schedule a job, you need to choose a trigger for it. The trigger determines the logic by which the dates/times are calculated when the job will be run. APScheduler comes with three built-in trigger types:

- date: use when you want to run the job just once at a certain point of time
- interval: use when you want to run the job at fixed intervals of time
- __cron__: use when you want to run the job periodically at certain time(s) of day

It is also possible to combine multiple triggers into one which fires either on times agreed on by all the participating triggers, or when any of the triggers would fire.
