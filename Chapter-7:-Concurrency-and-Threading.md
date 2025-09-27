Angara provides a simple and direct model for concurrent programming, allowing you to perform tasks in parallel and leverage modern multi-core processors. The model is built around a few core concepts: threads for executing code in parallel, and mutexes for safely sharing data between them.

All concurrency features are built into the language and do not require a separate module to be attached.

### 7.1. Spawning Threads with `spawn`

The primary way to create a new thread of execution is with the built-in `spawn` function. It takes a function to run as its first argument, followed by any arguments that the target function requires.

`spawn` immediately returns a `Thread` object, which acts as a handle to the newly created thread, while the provided function begins executing in the background.

```angara
attach io;
attach time;

// This function will be run on a new thread.
func count_to(n as i64) -> nil {
  for (let i as i32 = 0; i <= n; i = i + 1) {
    io.println(1, "Worker thread: " + string(i));
    time.sleep(0.5);
  }
}

export func main() -> i64 {
  io.println(1, "Main thread: Spawning a worker.");
  
  // Call `spawn`, passing the function to run and its arguments.
  let worker_thread as Thread = spawn(count_to, 5);
  
  io.println(1, "Main thread: Worker has been spawned and is running in the background.");
  io.println(1, "Main thread: Continuing with other work...");
  
  // The main thread can continue its own work here while the worker runs.
  
  // The program will not exit until all threads have completed.
  return 0;
}
```

### 7.2. Retrieving Results with `thread.join()`

Often, you need to wait for a background thread to finish its work and get its return value. The `thread.join()` method serves this purpose.

Calling `join()` on a `Thread` object will **pause the current thread's execution** until the target thread has completed. It then returns the value that was returned by the thread's function.

Because a thread can return a value of any type, the return type of `join()` is `any`.

```angara
attach io;
attach time;

// This function performs a "heavy computation" and returns a result.
func compute_data(input as i64) -> i64 {
  time.sleep(2.0); // Simulate work
  return input * 10;
}

export func main() -> i64 {
  io.println(1, "Main: Spawning computation thread...");
  let computation as Thread = spawn(compute_data, 42);

  io.println(1, "Main: Waiting for computation to finish...");
  
  // This line will block for approximately 2 seconds.
  let result_any as any = computation.join();

  // We must use `is` or a type assertion to safely use the result.
  if (result_any is i64) {
    io.println(1, "Main: Computation finished. Result is: " + string(result_any));
  }
  
  return 0;
}
```

### 7.3. Sharing Data and `Mutex`

When multiple threads need to access and modify the same piece of data (like a shared counter or a list), you must protect that data from being corrupted. If two threads try to modify a value at the exact same time, the result can be unpredictable. This is known as a "race condition."

Angara provides a **Mutex** (Mutual Exclusion) object to prevent race conditions. A mutex is like a lock that only one thread can hold at a time. To safely access shared data, a thread must:
1.  **Lock** the mutex.
2.  Read or modify the shared data.
3.  **Unlock** the mutex, allowing other threads to acquire the lock.

```angara
attach io;
attach time;

// A global list and a mutex to protect it.
let shared_log as list<string> = [];
let log_mutex as Mutex = Mutex();

func worker(id as string) -> nil {
  for (let i as i32 = 0; i < 3; i = i + 1) {
    let message = "Log entry from worker " + id + ", message #" + string(i);

    // --- Critical Section ---
    log_mutex.lock(); // Wait for and acquire the lock
    
    // This is the protected code. Only one thread can be here at a time.
    shared_log.push(message);
    
    log_mutex.unlock(); // Release the lock for other threads
    // --- End Critical Section ---
    
    time.sleep(0.1);
  }
}

export func main() -> i64 {
  // Spawn two workers that will compete for the mutex.
  let t1 = spawn(worker, "A");
  let t2 = spawn(worker, "B");
  
  // Wait for both threads to finish.
  t1.join();
  t2.join();
  
  io.println(1, "--- Final Shared Log ---");
  for (entry in shared_log) {
    io.println(1, "- " + entry);
  }

  return 0;
}
```

In the example above, even though the workers are running concurrently, the mutex guarantees that each call to `shared_log.push(message)` is an **atomic** operation. Without the lock/unlock calls, the internal state of the list could become corrupted, leading to crashes or incorrect data.