# MLFQ + Stride Scheduling MileStone 1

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

___

### 1. MLFQ scheduling

sysproc.h:struct proc 에 변수를 추가하겠다.
*  int level : 해당 process의 MLFQ level을 저장한다.
*  int to_lower : 0으로 초기화된 변수로, level변수에 해당하는 MLFQ 에서 몇번이나 scheduler에 의해 호출되었는지를 저장한다. 
*  uint finish_time : 현재 tick + level에 따른 different quantom 을 더해 설정해준다. 

####  1.1   3-level feedback queue

현재 round-robin으로 구현되어있는 ptable을 linked list로 바꾸어줄 것이다. ----------------------------------------------------------(2)<br>
ptable0가 0-level feedback queue라고 하자(higher priority).  
timer interrupt가 발생하여 <br>
-  vector.S -> alltrap -> trap.c ( tick++, wakeup(&tick), yield) -> sched -> swtch (old, scheduler)   

가 일어나게 되면 proc.c:scheduler()의 swtch(scheduler,new)가 발생한 직후로 돌아온다.  
이시점에서는 현재 timer interrupt를 발생하기 전에 실행중이던 process에 접근을 할 수 없기 때문에 ( 이 시점 myproc을 호출하게되면 scheduler가 호출이 된다 )   
sched 호출 직전에 myproc을 호출해서, proc에 추가해준 to_lower 가 5인지, priority가 not lowest인지 확인을 하고, priority를 내려준다.(aging) -------(1)

#### 2. each level has different time quantum

1. selecting runnable process ( round robin policy )
context switch to scheduler가 일어나면, scheduler는 memory를 kernel이 바라보는 구조로 바꿔준 이후에 sti(); acquire(ptable.lock)을 한다.  
runnable process를 찾는 과정에서는 순차적으로 P0 P1 P2 에서 linear하게 찾아내면 될 것 같다.  

2. different leve, different time quantum.
선택된 프로세스의 to_lower을 하나 증가시켜주고, finish_time을 현재 tick에 level에 따른 1,2,4를 더해 설정해 주도록 한다.    
timer interrupt가 발생하면 trap함수까지 진입을 하는것을 막지는 않고, trap 함수에서 tick을 증가시켜주는 부분이후에 현재 process의 finish_time<tick 이면, yield()를 호출하지 않도록, 즉 interrupt는 발생했으나, context switch는 일어나지 않도록 해주겠다.

#### 3. to make starvation-free 

starvation을 막기위해서, priority boosting 을 사용한다.  
boosting process를 새로 하나 만들어서, scheduler의 candidate로 올려줄 것이다.  
boosting process는 scheduler()의 처음 호출 이후 호출 시마다 100tick 간 sleep을 시킬 것이고, 호출이 되면, 무조건 다음 scheduling의 대상이 되도록 한다.  
그 방법은 timer interrupt가 발생하는 경우에 MLFQ에서 우선적으로 선택 할 수 있도록 ptable0 (linked list로 바꾸어주었음) 의 header 가 항상 <sleeping or runnable> boostring process를 가리키도록 하는 것이다.  
이런 구현은, trap.c에서 yield는 wake 이후에 불리기 때문에 무조건 boosting process가 다음 scheduled process의 대상이 된다. -----------(3)<br>
boosting process의 행동은 2 tick 혹은 4tick 의 시간동안 CPU time을 가져야 하는 프로세스가 있다면, 그 프로세스의 CPU점유가 끝난 후에 불리도록 구현할 것이다. 아니면, 100tick마다 우선적으로 cpu를 돌려 받게 할 수도 있다.

#### Problems

(1) 조금더 생각을 한다면, 저부분( sched() )의 코드를 굳이 건드리지 않고 scheduler가 역할을 해줄 수 있도록 할 수 있을수도 있을것 같긴하다. queue를 무식하게 다 돌지 않기위한 방법이긴한데 위험한 것 같다.  
(2) 위험할 수 있다. ptable의 구조를 아예 바꿔버리는 것이기 때문에 다른함수에서 ptable을 호출하는 부분을 전부 바꿔주어야 할 수도 있을 것 같다.  
(3) scheduler는 main.c : mpmain() 의 마지막 호출 함수인 scheduler()에서 불리기 때문에 괜찮을것 같기도 하다.. scheduler의 for(;;)문 들어가기전에 실행할 수 있어주도록 만들면 될 것 같다. 하지만 명세에 어긋나는지는 모르겠다. 굳이 process로 만들지 않고 scheduler 안에 100tick마다 넣어서 해결 할 수 있을것 같기도하다..  

___

### 2. Stride Scheduling

####  1. combining Stride scheduling with MLFQ

<!--도중에 interrupt가 걸려도 괜찮을지는 모르겠다.  -->
void set_cpu_share(int share) 의 declaration을 갖는 systemcall을 구현한다.  
share은 CPU percentage이다.  
처음에는 MLFQ의 cpu_share을 100(%)로 정해주자. (when scheduler() called by main when we build qemu-nox with 1 cpu )  
user process에서 set_cpu_share() 불리는 시점에서 이제 MLFQ의 share을 뺏을건데, 뺏고나서의 MLFQ의 share이 20 밑으로 떨어지는지 확인한다.  
<!--지금 stride scheduler 가 지니고 있는 percentage sum 과 합해서 80이 넘가는지 확인한다.  -->
떨어진다면, exception handling 을 통해, 부른 프로세스를 종료시키겠다. 잘못된 요청이니깐. ----(4) <br>
떨어지지 않는다면, 해당 process를 MLFQ에서 pop시켜주고, stride scheduler가 관리하는 priority queue에 pass값 0을 넣은상태로 push 해준다.

struct stride_table stable을 구현한다.
stable은 최대 NPROC(64)개의 entry를 가지는 min heap으로 구현한다.  
(pass,proc*)의 정보를 통해 lowest pass를 가진 proc을 stable[0]으로 접근할 수 있도록 구현하고, 그 두번째 인자인 proc을 골라 switching 대상으로 넘겨줄 것이다.

이제 stride랑 MLFQ가 합쳐지는 부분인데,  
MLFQ또한 stable의 entry로 넣어주고, Stride에서 min pass를 가진 process를 뽑는 이 코드부분은 scheduler()에서.. 적절히 넣어주면 될 것 같다.

Maybe  
pq 구현이 힘들면 그냥 64개짜리 배열에서 linear 하게 pass 값이 가장 낮은애를 불러도 될 것 같다.

<!--
3개의 priority queue를 만드는데(X)
top의 pass가 가장 작도록 min-heap으로 구현해야 할 것 같다. operator overloading 같은건 없긴 하지만, 어짜피 구조체 사용하고 heap 자체를 내가 구현할거라면 크게 상관없을 것 같다. pass 외에는 현재 level 의 pq 에서 몇번이나 실행되었는지를 올려주어야 할 것 같다. pq가 empty인지를 확인하는 배열도 필요할 것 같고. ptable 은 process table 이니깐 proc.c에 선언이 되어있다. proc[0] 부터 여기서는 최대 64개인가까지 보네.


timer interrupt

tick을 증가시키는 부분에서 wake가 호출이 같이 되는데 그때 boosting하는 sleeping 상태의 프로세스를 깨워서 다시 schedulable 하게 해주자. 사실은
스케줄 가능하도록하는게 아니라 아예 바로 실행을 한번 해주면 좋은데 뭐 highest priority 에 pass 0 으로 넣어주면 다음에 발탁되긴 하겠다.
wake 는 wake1을 부르는데 runnable로 바꿔주는것 밖에 없긴해서 이부분은 고쳐줄게 없을듯. 처음에 스케줄러 호출시 (OS 시작시) scheduler를 부를텐데 그때 boosting 프로세스를 부르고 재워주면 되겠네 alarm으로나. sleep으로나. tick 을 1/tick period 로 해주면 1초에 한번씩 깨어나서 그다음에 호출이 되겠지요. 그런데 context switch가? boosting 하는 과정에서 일어나면 어떻게 될까? interrupt나. 
different quantom when priority different 
이부분을 어떻게 구현을 해줘야 하나.

int
sys_uptime(void)
{
  uint xticks;

  acquire(&tickslock);
  xticks = ticks;
  release(&tickslock);
  return xticks;
}

-->
