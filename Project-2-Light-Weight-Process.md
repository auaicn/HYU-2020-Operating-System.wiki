<h2> Notes.. </h2>  

#### 2020.06 (During Semester)  

__Below Solved but not implemented.__  

~~I want my source code scored late with at most 70% of total score. I need my whole souce code to be changed.~~  
*Tried to design my own, but touched so many srcs to achieve some performance. I thought it would..*  
*I detected some problems, but time lacks, as well as my understanding of xv6 is not sufficient.*  
*Also I edited my project __#1__(it's previous project) implementation and it works fine now with cleaner code but, threads have some problems...*  
*my designs below, feeback is a little bit needed*  
*No test is available for now. It seems.. eip points wrong (0xFFFFFFFF) or start_routine although it is not working thread, but master thread.*  
*Sometimes master thread calls `thread_exit()` -> esp(register) may not be set well ?*

#### 2020.10.26 (After Semester)  

the problem (above) I realized doing project 3 (file system, and it was concerned with the problem) was  
> not specifying return statement of function.  

unlike normal C-programming, xv6 is strict to return specification for each function.  
and does not automatically add `return 0;` to each function, if not added. explicit notation was mandatory.  
Not doing so, I thought it was my mistake in other parts and could not figure it out.  

---

<!-- <h2> Overview   </h2> -->

<h3> Previous Project </h3>  


```
trap.c
 if(p -> multi_threaded == 0){
      // Single Threaded
      p -> time_allotment--; 

      if(( p->time_allotment % time_quantom[p->lev] ) != 0){
        // Time LEFT not sched
        return;
      }else{
        // alloted time quantom Finished 
        // yield will do extra jobs
            // MLFQ, Queue adjusting
            // STRIDE, time allotment resotration
        // to differentiate yield() from system call
        p->from_trap = 1;
        yield();
}
```

Implementing Project1 : MLFQ and STRIDE scehduling,    
to gurantee the time quantom of scheduled process, and reduce overhead caused by switchkvm() switchuvm().. etc,   
If not finished it's alloted time, I directly returned from `trap.c`, no yield is called and thus no `sched()`, no scheduling by kernel(scheduler).  
It was so much on performance, but a lot need to edit original source code.  

## Project2  

### 1. pthread_create operation   

First of all, some variables are need for thread.
Thread has almost same structure with process. So I reused the sturcture with some added features.  

```
proc.h:struct proc:
 // LIGHT WEIGHT PROCESS
  int multi_threaded;
  int tid;
  int num_thread;
  int ret_val[NTHREAD];
  int last_visited;
  struct proc* master_thread;
  thread* threads[NTHREAD]; // Master thread would be index 0
```

multi_threaded is critical in flow. It is 
* set to 1 when thread_create is called for the first time
* set to 0 if remaining thread is only the master thread itself after some thread terminates.  

while ptable lock is acquired.  
num_thread is number of how many thread_create is called. with this variable,  
threads[0] to threads[num_thread] is filled with pointer to thread, threads[0] is master thread itself.  

```
proc.c:thread_create()
    nt -> multi_threaded = 1;
    nt -> master_thread = p;

    // threads share pg dir
    // actually essence of LWP
    nt -> pgdir = p -> pgdir;

    // copy of size
    // used in allocuvm() call to get changed size and check them.
    int sz = p -> sz;

    // actually, rounded up value is alreay stored. (round not needed)
    sz = PGROUNDUP(sz);

    if((sz = allocuvm(nt -> pgdir, sz, sz + 2 * PGSIZE)) == 0)
        panic("allocuvm");

    // parent has to know increased user memory size.
    // thread cannot be more than one for now
    // apply new total allocated size
    p -> sz = sz;
    nt -> sz = sz;
```
two pages are allocated and set as user memory by `allocuvm()` call.  
one page is allocated for kernel stack, by `kalloc()` in `allocproc()` or my own` allocthread()` call.  
next insturction of newly created thread is set to forkret()
>    p -> context -> eip = (uint)forkret;

because in my implementation thread is not scheduled directly by scheduler, but only by LWP context switch in trap.c,  
the thread enters forket without having ptable lock. so release is needed.  


### 2. pthread_join operation  

```
proc.c:thread_join()
// thread table adjustment here.
    for(;;){
        if(gosleep){
            cprintf("master woke from sleep\n");
            sleep(curproc,NULL);
            cprintf("master woke from sleep\n");
            acquire(&ptable.lock);
        }
        // other thread's signal could wake up this process.
            
        thread* lookup = curproc->threads[threadid];
        cprintf("lookup : state %d, tid %d\n",lookup->state,lookup->tid);
        if(lookup->state == ZOMBIE){
            found = 1;
            kfree(lookup->kstack);
            *(int*)retval = curproc -> ret_val[threadid];

            // adjusting thread table
            curproc->num_thread--;
            for (int j=threadid;j<curproc->num_thread;j++){
                curproc->threads[j] = curproc->threads[j+1];
                curproc->threads[j] -> tid = j;
                curproc->ret_val[j] = curproc->ret_val[j+1];
            }

            if(curproc->num_thread == 0)
                curproc->multi_threaded = 0;

            // deallocuvmcurproc->pgdir,old,now()

            release(&ptable.lock);
        }

        if(found)
            break;

    }
```
saved thread's routine's return value is set to join() 's argument, then the value can be used in user-level.  
if waiting-for target already became zombie, immediate return is implemented.  
also other threads, processes can wakeup the master thread.  
To prevent the case, one more loop is wrapped, the loop is broken when tid == theadid (argument) sends the signal.  


### 3. pthread_exit operation  


much same with `proc.c:exit()` function.  
closes open files, save return values for join operations in `master_thread -> ret_val` array.  
do not cleanup or deallcate for now.  
join operation would do it.  

<h2> Requirements </h2>  
<h3> perfect interaction with Project 1 </h3>

Implementing Project2, I **tried to avoid calling swtch directly from scheduler to thread.**  
If a runnable process ( not thread ) is scheduled(selected in scheduler()) for time_quantom,  
scheduler check whether it is multithreaded program ( once it calls thread_create until all except main(master) thread is terminated using thread_create() )  
then give cpu usage to the process itself (**Master thread**).  
There, calling swtch directly from scheduler to thread is prevented but opposite direction is not assured.  

in case Timer Interrupt happens, checking IDT declared in Vectors.S, call alltraps, we enter `trap.c`.  
if entered process or thread has two condition,  
1. multithreaded process 
2. used up whole time quantom 
then, call yield() as normal ( as project 1 implmentation )
but in case condition 2 does not meet, then context switching between LWP occurs here.  

```
trap.c
        acquire(&(ptable.lock));
        p -> state = RUNNABLE; 
        // release(&ptable.lock);

        for (int i=0;i<=mthread->num_thread;i++){

            // idx for round robin implementation            
            int idx = (p->tid+(i+1))%(mthread -> num_thread + 1);
            next_th = mthread->threads[idx];
            // cprintf("runnable%d running%d sleeping%d\n",RUNNABLE,RUNNING,SLEEPING);
            // cprintf("%d, state %d \n",idx,next_th->state);

            if(next_th->state!=RUNNABLE)
                continue;

            mycpu()->proc = next_th;
            next_th -> state = RUNNING;
            release(&(ptable.lock));
            swtch(&(p->context), next_th->context);
            return;
      }
```

from the master thread ( master thread's master thread is itself )  
as original scheduler is implemented, by looking master threads' threads (thread table) find next runnable thread.  
if found, make selected thread's state to be RUNNING and then swtch context from old to new.  
after swtch() call, return is attached for handle the flow when old process got cpu usage again.  
Re scheduled old process will return directly and proceed the flow of itself.  
