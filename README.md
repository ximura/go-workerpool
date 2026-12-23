# go-workerpool

## Proposed public API

```go
type Job func(ctx context.Context) error

type Pool interface {
    //     Submits a job for execution.
    // Responsibilities:
    // - Accept a job while the pool is running.
    // - Block if the queue is full (backpressure).
    // - Respect the caller's context while waiting for queue capacity.
    // - Return an error if the pool is shutting down or stopped.
    // Important: Submit returning nil means the job was accepted into the pool, not necessarily that execution succeeded.
    // A job is accepted at the moment it is successfully handed off to a worker or inserted into the queue.
    Submit(ctx context.Context, job Job) error

    // Initiates graceful shutdown.
    // Responsibilities:
    // 1. Stop accepting new jobs.
    // 2. Allow already accepted jobs to execute.
    // 3. Wait for queued and running jobs to finish.
    // 4. Stop worker goroutines.
    // 5. Respect the shutdown deadline.
    // 6. the timeout only stops the caller from waiting. Shutdown continues asynchronously after the caller's timeout.
    Shutdown(ctx context.Context) error

    // Initiates immediate cancellation.
    // Responsibilities:
    // - Cancel the pool-level context.
    // - Propagate cancellation to currently executing jobs.
    // - Stop workers from taking additional jobs.
    // - Discard jobs that have not started, according to the chosen cancellation policy.
    Cancel()

    // Waits until the pool has completely stopped.
    // Responsibilities:
    // - Block until all worker goroutines exit.
    // - Allow the caller to stop waiting through its context.
    // - Not initiate shutdown by itself.
    // - Calling on already stopped pool returns immediately
    Wait(ctx context.Context) error
}
```

## Graceful shutdown

Suppose we have:
- 4 workers.
- 10 queued tasks.
- 4 currently executing tasks.
We call Shutdown().

What should happen to the 10 queued tasks? What happens to concurrent submissions?

- Reject new submissions.
- Finish the 4 running jobs.
- Execute all 10 queued jobs.
- Terminate workers after the queue is drained.

## Forced cancellation:
- Reject new submissions.
- Cancel running jobs through their contexts.
- Discard queued jobs.

## Cancellation

What's the difference between:
- Cancelling the context passed to Submit.
    - abort submission
- Cancelling the context passed to a running task.
    - Job receives cancellation signal
- Cancelling the entire pool.
    - Immediately cancel and discard pending jobs

```
Running
  |
  | Shutdown()
  v
Stopping
  |
  | All accepted jobs completed
  v
Stopped
```

## Queue capacity

Should capacity zero be allowed?

Queue capacity zero means no waiting queue. A submission waits until a worker is ready to receive the job.

## Task errors

Submit() returning an error can tell us whether submission succeeded. But how should we expose errors produced during execution?

Open question for now

## Synchronization

1. Worker is busy executing Job A.
2. Job B enters the queue.
3. Another goroutine calls Submit(Job C) and blocks because the queue is full.
4. Another goroutine calls Shutdown().

What happens to Job C?

Cancel submissions that haven't successfully entered the queue.