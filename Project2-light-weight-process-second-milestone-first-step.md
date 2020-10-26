# MLFQ + Stride Scheduling MileStone 2

## Project Specification
1. First step: Basic LWP Operations
 * thread_create() Implementation
 * thread_join() Implementation
 * thread_exit() Implementation

2. Second step: Interaction with other services in xv6
 * Interaction with system calls in xv6
  *exit
  *fork
  *sbrk
  *kill
  *pipe
  *exit
  *exit
  *exit
  *exit
 * Total stride processes are able to get at most 80% of CPU time. Exception handling is needed for exceeding request.
 * The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project.

---

Overview

<h2> Basic LWP Operations </h2>
1. <h3> thread_create() Implementation </h3>
1. <h3> thread_join() Implementation </h3>
1. <h3> thread_exit() Implementation </h3>

---

<h3> Notes </h3>  
Debugging PGFLT trap exception. (2020/05/16/23:50).  
Implementation for now is described.  
After `make CPUS=1 qemu-nox` command, sh is shown, but thread throws an error.  
I want my submission to be scored later. with (-30% score).  
Overall Implementation By referencing xv6 proc.c:fork() and reusing proc.c:allocproc()*  

<h3> 1. thread_create() Implementation </h3>  
`proc.c:allocproc()` prototype
> static struct proc* allocproc(void)  

* It allocates **PID, Kstack for Process(there TrapFrame, Address of Trapret function, Context, Forkret).  **
 * thread_create() internally calls allocthread() which I implemented
 * there, allocproc() is called, and by reusing code fragment of `fork()`, further thread informations are set.  

`proc.c:fork()` prototype
> int fork(void)  

1. It sets `sz` that points last **rounded(rightmost 12 bits 0) address of heap**, parent to be pointer to caller process(master thread)
2. It also copies trapframe, file descriptors and current working directory of caller process' to its own.  
3. Finally, it makes the thread's state RUNNABLE so that it can be scheduled next time.

When the thread is scheduled for the first time, flow is like below
> proc.c:forkret() -> trap.c:trapret -> [what trapframe->eip saves.]  

Here, trapframe ->eip is not changed although %eax is changed to diffentiate return value.  
we need another flow after returning from trap, but don't care about it's return value after trap escaping.  

```
proc.c:thread_create()
  *new_thread -> tf = *p -> tf;
  p->tf->eip = (uint)start_rountine;
```

So, trapframe -> eip become start_routine.  

<h3> 2. Private Memory Implementation </h3>

what we need to implement more is **UserStack allocation**,  
but I couldn't find user stack allocation method. except `kalloc()` that allocates kernel memory.  
For per-thread kernel starck for priviledged instruction, I used `kalloc()` in `allocthread()`.  
For per-thread user stack for library call,** I used master-threads' user space by seperating master-threads' user space**.  

```
proc.c:thread_create()
  new_thread -> sz = p -> sz + (p -> num_thread) * 2 * PGSIZE;
  new_thread -> sz -= 8;
  *(int*)(new_thread->sz) = ((int*) arg)[0];
  new_thread -> sz += 4;
  *(int*)(new_thread->sz) = ((int*) arg)[1];
  new_thread -> sz += 4;
```

Also for at most 2 arguments to be passed, arguments are typecasted and stored in the implemented user stack.  

Thread Scheduling Policy

threads are not in ptable, nor stable (Stride scheduled process table).  
It is within a process, and if multi-threaded process is selected by the scheduler,  
by round robin policy, thread to run is selected, and Timer Interrupt forces context switch every 1 ticks.  
  ```
proc.c:allocthread()
  acquire(&ptable.lock);
  p->threads[++(p->num_thread)] = p;
  release(&ptable.lock);
```

<h3> 2. thread_join() Implementation </h3>  

After a successful call to `pthread_join()`, the caller is guaranteed  
that the target thread has terminated.  The caller may then choose to  
do any clean-up that is required after termination of the thread  
-man7.org-  

My Implementation is below.

```
proc.c:thread_join()
{
  struct proc * curproc;
  curproc = myproc();

  kfree(curproc -> kstack);
  sleep(curproc,NULL);
  
  *(int*)retval = curproc->ret_val[threadid];
  return 0; // success
}
```

I implemented `kfree()` in exit but, it was job for join.  
join sleeps on chan( actually address of Master thread ).  
`wait()` is not reusable because, after it wakes up it cleanup.  
because Master-thread and working-thread shares its pgdir,  one thread's termination shouldn't remove mapping table.  

```
proc.c:wait()
if(p->state == ZOMBIE){
        // Found one.
        pid = p->pid;
        kfree(p->kstack);
        p->kstack = 0;
        freevm(p->pgdir);
        p->pid = 0;
        p->parent = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
        release(&ptable.lock);
        return pid;
      }
```


---

<h2> Reimplmentation of Project 1 : MLFQ, STRIDE scheduling method.  </h2>
`'ticks'` variable is reachable at any code that includes `"defs.h"`  and so does `proc.c:boost()`, because it is also declared there.  
Since `ptable` is not visible at `trap.c`, I implemented boosting method done in `proc.c:scheduler()` before deciding next process in Project 1,  
Incrementing ticks, checking if ticks divisible by boosting period is more clearer.  
![image](/uploads/189c1d3defe410ad8bdaa55d58498090/image.png)  
Distinguished from ticks, MLFQ_ticks is **MLFQ scheduled programs' exclusive uptime**.  
