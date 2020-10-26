
<h2>1. Process / Thread  </h2>  
• Write briefly about Process and Thread.   
• Write briefly about context switching in both sides.   
<h2>2. POSIX thread : Write briefly about pthread library.  </h2>
• int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *),void *arg);   
• int pthread_join(pthread_t thread, void **ret_val);   
• void pthread_exit(void *ret_val);   
<h2>3. Design Basic LWP Operations for xv6  </h2>
• Write down your understanding of milestone 2.  
• Write a rough design for Milestone 2.  
  
___
  
<h2>1. Process / Thread  </h2>

<h3> Process  </h3>  
1. Abstraction for running program
2. Abstracted, so as to achieve CPU utilization and avoid unlimited direct execution.
3. has Context, to maintain essential CPU states while scheduled.

<h3> Thread </h3>  
1. smallest sequence of programmed instructions that can be manage by a scheduler  
2. exist within a process as subsets of a process  
3. may share and use the process resources. ( pass, stride, time quantom, level, time allotment and so on...)  
4. has its own independent flow of control as long as its parent process exists.  
5. light-weight in terms of context switching between same pthread_group requires much more less cost than that of it between processes.  

<h2> 2. POSIX thread </h2>

Definition of functions related to pthread is in `"pthread.h"` file.  
**Compile and link with -pthread** needed.  

<h3>Creation and Termination</h3>

created with `pthread_create () `call

    int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine) (void *), void *arg);  

explicitly we have to handle allocated struct pthread_t variable's pointer to it.  
it specifies 'attributes' with pthread_attr_t structure.  
 we can also set or get attributes with pthread_APIs.
 even the sched policy can be set using `pthread_attr_setschedpolicy ()`  
it desinates 'start_rountine' with arguments  
RET : return value is 0 on success, different from fork() which returns ID for created one.  

<h3>The threads library provides three synchronization mechanisms:  </h3>  

1. mutexes (Mutual exclusion lock) 
 * Block access to variables by other threads.  
 * This enforces exclusive access by a thread to a variable or set of variables.  

2. joins   
 * Make a thread wait till others are complete (terminated).     

3.  condition variables   
 * data type pthread_cond_t   

<h2>3. Design Basic LWP Operations for xv6  </h2>

Starting without base,  
Implementing starts with abstracted data type.  
vaiables similar with pthread_t, pthread_mutex_t, and other structs may have to be implemented.  

<h3>When thread_create () is called,</h3>  
`proc.h::struct thread` structure is created, which  
* has same properties of caller process (thread)
* but not for it's own stack.  
* connection between callee and caller has to be implemented

Here, pick **segment** from free-list and then give it to created thread.  
it may have its' own state, control vairables for further execution.  
Those data may be implemented in thread structure.  

  
<h3>For thread_join () Operation,  </h3>
maybe sleep (char* chan) and wait () system call can be reused.  
Following data between callee and caller which is implemented when created,  
let caller sleep until callee(thread)  finishes its function  
  
A caller may have multiple threads.  
Then such situations may occur.  
 callee(thread) execution done, its signal to wakeup caller may be different what caller was waiting for.  (such as wait(pid))
Two implementation is available,
* make list of signal on proc.h::struct proc
* caller do not distinguish signal, while waiting(sleeping).  

<h3>For thread_exit () Operation,</h3>  
thread_exit () system call may not be reused.  
* free segment allocated to the thread 
* wakeup or at least give signal to parent process.  
* careful if caller(parent) process has already died (in case join is not callled)  
* not remove from process table or the others, just change it's state
* deallocation will be held when parent process calls exit () 

※ exit () is different from thread_exit (). threads only call thread_exit (), not exit ()  

<h3> Adjusting Previous Project to Project 2  </h3>  
time quantom quaranteed by not calling yield () although the timer interrupt has occured.  
For preventing starvation, and because in trap.c there is no authority to access ptable(as well as mlfqtable, stride heap),  
make some global variable (which can be accessed while proc.c::scheduler () is proceeded) to be set True (or 1).  
Then priority_boosting process will not be ignored. (Cleaner(?) way than my implementation in Project 1)  
Boosting will be held after scheduler retrieves CPU control, before runnable process is chosen.    

<h3> Notes </h3>  
* state checking for caller process will be needed
* maybe proc.h::struct proc structure should include some  more variables.  

<h3> Questions </h3>
* cpu_set_share is accumulated to parent process?  

