# go-workerpool

## Proposed public API

```go
type Job func(ctx context.Context) error

type Pool interface {
    Submit(ctx context.Context, job Job) error
    Shutdown(ctx context.Context) error
    Wait(ctx context.Context) error
    Cancel()
}
```

## Graceful shutdown

Suppose we have:
- 4 workers.
- 10 queued tasks.
- 4 currently executing tasks.
We call Shutdown().

What should happen to the 10 queued tasks? What happens to concurrent submissions?

Not started tasks should be cancelled, as there were not started and no usefull work were done. If we talking about persistance work queue (can be an option when worker pool created) work should be added to persistance storage, for example Postgres, with state queued, so that it can be re taken on restart (this seems to be very advanced option)

## Cancellation

What's the difference between:
- Cancelling the context passed to Submit.
    - if context already canceled no work should be added to pool, Submit should return error
- Cancelling the context passed to a running task.
    - Running task should start gracefull shutdown, create new context with small timeout (for example 5 second) to be able finish/rollback/clean-up current work
- Cancelling the entire pool.
    - Should stop accepting new work (something like change state from Running to Stopping), pass cancelation to running jobs (for example call Cancel on all active). Drop queue work that wasn't started.

## Queue capacity

Should capacity zero be allowed?

Zero should mean that pool can have only active jobs. If we reached limit of concurent active job, new submits are rejected.

## Task errors

Submit() returning an error can tell us whether submission succeeded. But how should we expose errors produced during execution?

Pool should give posibility to recieve job result, success or error.
So interface should have some Result method that return channel, channel type should be job id and result (can be error)