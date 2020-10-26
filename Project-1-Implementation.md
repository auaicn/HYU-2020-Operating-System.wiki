# MLFQ + Stride Scheduling MileStone 2

## Project Specification
1. First step: MLFQ
 *  3-level feedback queue 
 * Each level of queue adopts Round Robin policy with different time quantum.
 * Each queue has different time allotment.
 * To prevent starvation, priority boost is required.

2. Second step: Combine the stride scheduling algorithm with MLFQ 
 * Make a system call (i.e. cpu_share) that requests the portion of CPU and guarantees the calling process to be allocated that CPU time.
 * Total stride processes are able to get at most 80% of CPU time. Exception handling is needed for exceeding request.
 * The rest 20% of CPU time should run for the MLFQ scheduling which is the default scheduling in this project.

## Overview

1. MLFQ scheduling
 1. 3-level feedback queue  
 2. each level has different time quantum  
 3. to make starvation free  
2. Stride Scheduling
 1. combining Stride scheduling with MLFQ
 2. adsf
 3. adsf
<br><br>

---

## to implement MLFQ scheduling,  
in `struct ptable `,  
*   I added multilevel (3-level) queue(array implemented) who's element is not actual proc structure but it's pointer (struct proc*)to it.  
*   Also maintains q_size[level] when cpu_set_share is called by user program.  
*   ARRAYQUEUE is actual array used in scheduling.  

~~~
proc.c::
#define DEPTH_QUEUE (3)
struct {
  struct spinlock lock;
  struct proc proc[NPROC];
  struct proc* ARRAYQUEUE[DEPTH_QUEUE][NPROC];
  int q_size[DEPTH_QUEUE];
} ptable;
~~~
stable has 'proc' field releated to STRIDE scheduling.
its' element is not actual proc structure but its' address ( pointer )
stable.proc[0] value is &mlfq, "struct proc mlfq" is declared in proc.c:scheuler()
its' pid is set arbitarily but share, pass is set to 100, 0.
~~~
proc.c::
struct {
  struct proc* proc[NPROC];
  int stable_size;
} stable;
~~~

first of all we initialize value of ptable and stable's initialized to 0 (because it's globally declared) but not as I want.  
I want ptable.q_size[] and stable.stable_size to be -1 to ensure that  
*with size x, corresponding element with index 0 to x is to be filled with meaningful value ( struct proc* )*   
  
I initialized value in proc.c::userinit() because it is before allocproc() first called,  
which is the time ptable.q_size[0 to 2] is incremented.  
If initialized in scheduler(),   
globally ptable.q_size[] is initialized to 0 and then incremented to 1 and setted again -1 .  
**It's not what I wanted.  **

~~~
proc.c::userinit()
  for (int i = 0; i < DEPTH_QUEUE; i++)
    ptable.q_size[i] = -1;
  stable.stable_size = -1;
~~~

~~~
 proc.c::scheduler()
min_index = 0;
    for (i = 0; i <= stable.stable_size; i++ ){
      if(stable.proc[i]->state != RUNNABLE)
        continue;
      if(stable.proc[i] -> pass < stable.proc[min_index] -> pass){
        min_index = i;
      }
    }

    // even MLFQ's pass has to be added.
    p = stable.proc[min_index];
    p->pass += MULTSTRIDESHARE / p->share;
    min_pass = p->pass;

    int found = 0;
    if(min_index == 0){
      // MLFQ scheduling
      //for(p = &ptable.proc[NPROC];p!=ptable.proc;p--){
      //for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      for(i = 0; i < DEPTH_QUEUE; i++){
        for (j = 0; j <= ptable.q_size[i]; j++){
          p = ptable.ARRAYQUEUE[i][j];
          if(p->state != RUNNABLE)
            continue;
          if(p->share)
            continue;
          found = 1;
          break;
        }
        if(found)
          break;
      }
    }
~~~

Following is code-flow when timer interrupt occurs <br>
    `vector.S -> alltrap -> trap.c ( tick++, wakeup(&tick), yield) -> sched -> swtch (old, scheduler)` <br> <br>

## To gurantee time_quantom

although timer interrupt ouccurs, we can escape from running MLFQ scheduled <br>
    `vector.S -> alltrap -> trap.c ( tick++, wakeup(&tick), **yield**) ` <br>

we can make **yield** not to be called if <br>
    start_tick + time_quantom[process->level] < total_tick <br>
then we can prevent our 'not time quantom satisfied' process to yield ( give up using cpu )
even boosting process is postponed 1 to 4 tick here. <br><br>

I wanted to handle process' position in multilevelqueue but ptable access is not allowed here
~~~
trap.c
uint total_ticks;
int time_quantom[3] = {1,2,4};

trap.c:trap()
if(myproc() && myproc()->killed && (tf->cs&3) == DPL_USER)
    exit();

  // Force process to give up CPU on clock tick.
  // If interrupts were on while locks held, would need to check nlock.
  if(myproc() 
    && myproc()->state == RUNNING 
    && tf->trapno == T_IRQ0+IRQ_TIMER){

    struct proc* p = myproc();
    
    if(p->share == 0){
      acquire(&tickslock);
      total_ticks++;
      release(&tickslock);
      
      if(p -> start_tick + time_quantom[p->lev] > total_ticks)
        return;
      else{
        p->age--;
        if(p->age == 0){
          if(p->lev != 2){
            p->lev++;
            p->age = 5;
          }
        }

      }
    }else

    p->from_trap = 1;
    yield();
  }
~~~

# maintaining queue,stack_size and distributed mlfq's share  
  
After some some user process is finished and then calls exit()  

Case " the process had been being MLFQ scheduled when it ended"  

* dequeue the process from ptable.ARRAYQUEUE[theprocess->level]    

Case " the process had been being STRIDE scheduled when it ended"  
*    dequeue the process from stable 
*    terminated process' share is retrieved and share of mlfq (virtual) is icremented by follwing amount  
   
Then after the process's parent process handles wait() func, finished zombie-state child process will be killed, terminated in ptable.proc table ( actual queue !! )  
~~~
proc.c::exit()
struct proc* t;
  if(curproc -> share == 0){

    // MLFQ scheduled process exits
    for (int i=0;i<=ptable.q_size[curproc->lev];i++){

      t = ptable.ARRAYQUEUE[curproc->lev][i];
      if(t == curproc){
        ptable.q_size[curproc->lev]--;
        for (int j=i;j<=ptable.q_size[curproc->lev];j++)
          ptable.ARRAYQUEUE[curproc->lev][j] = ptable.ARRAYQUEUE[curproc->lev][j+1];
        
        break;
      }

    }
  }else{

    // STRIDE scheduled process exits
    for (int i=0;i<=stable.stable_size;i++){

      t = stable.proc[i];
      if(t == curproc){
        stable.stable_size--;
        for (int j=i;j<=stable.stable_size;j++)
          stable.proc[j] = stable.proc[j+1];
        
        break;
      }

    }
    stable.proc[0]->share += curproc->share;
  }
~~~

# Total_ticks added
`ticks` increases whenever timer interrupt occurs, but  
`total_ticks` is increased if and only if timer interrupt occurs **while running MLFQ scheduled process**  
boosting process is called when every `total_ticks` increased 100 times.  
and boosting process may be postponed a little bit if ensuring time_quantom of running MLFQ process.  

~~~
trap.c
uint ticks;
uint total_ticks;

trap.c::trap()
if(cpuid() == 0){
      acquire(&tickslock);
      ticks++;
      wakeup(&ticks);
      release(&tickslock);
    }

    .....
      acquire(&tickslock);
      total_ticks++;
      release(&tickslock);
    lapiceoi();
    break;

proc.c::scheduler()
    ....
    if(total_ticks % PERIOD_BOOSTING == 0){
      boost();
      //queue_table_lookup();
    }
    ....

proc.c::boost()
void 
boost (void)
{
  //cprintf("[boosting]\n");
  for (int i=0;i<NPROC;i++)
  {
    if(ptable.proc[i].pid == 0)
      break;
    ptable.proc[i].lev = 0;
    ptable.proc[i].age = 5;
  }
}
~~~


### Results

Entering "test_master" command after "make CPUS=1 qemu-nox" build would like show those results.

*  (pic1) because STRIDE scheduling is implemented,  two child process ('test_stride with arg 10' and 'test_stride with arg 40') finished in almost same time.

*  (pic1) in STRIDE scheduling, mlfq retrieves share after cpu_share_requesting process ends. So multiple Execution of "test_master" does not cause error 

*  (pic1) by Causing interrupt by pushing Ctrl+P (in macbook?) or my man_made user_program ptable_lookup ( actually it shows multivel queue element by it's level)
we can show all processes run in turn, but "test_mlfq 0" finishes so fast.  

*  **(pic1) if user_process repeatedly call yield(), total_tick is not increased so the process not aging so in my implementation, pic1 shows there cannot be lev2 element. frequently yield() calling process is the model of process with frequent IO requests. It has to be in queue of higher priority. The result is not same with one in piazza but in my implementation, it is exactly what I wanted. **  
* (pic2) time_quantom implemented. number of stars decrease only when age is decreased.  
if process->age not decreased by quantom-guaranteeing, stars not decreases.
the image shows num stars decreases by 1 line when level is 0, by 2 line when level is 1, 4 line when level is 2  

~~~
about pic 2...
trap.c:trap() when timer interrupt occued, myproc() returns non-zero ( that is, running process is not kernel, but user process ) and share is 0 ( the process is 
being scheduled by MLFQ scheduler )   
      cprintf("pid[%d] lev[%d] ",p->pid,p->lev);
      for(int i=0;i<p->age;i++)
        cprintf("*");
      cprintf("\n");
~~~

pic 1
![image](/uploads/7b40659e6d4094f8b7864feec93436c2/image.png)

pic 2
![image](/uploads/2caf8fa3e616dc8dad96729d8262bd17/image.png)

