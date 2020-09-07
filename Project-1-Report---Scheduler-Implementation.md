# **Project 1 Report - SCHEDULER IMPLEMENTAION** <br>
2018008395 박정호<br><br>

***
## How to Compile My Code<br><br>
우리가 사용가능한 option은 총 3개다. `SCHED_POLICY`, `MLFQ_K`, `CPUS` 가 그것인데, 각각 default가 `DEFAULT`, 1, 8이다. 이는 옵션을 아무것도 지정하지 않았을 때, 기존 xv6와 동일하게 작동할 수 있도록 하기 위해서 정한 값이다. 즉, 아무 옵션도 주지 않는다면 기존 xv6의 round robin scheduler가 작동한다. <br>
make 예시는 다음과 같다.

> 1. multilevel queue scheduler, CPUS = 1 선택 시<br>
> make SCHED_POLICY=MULTILEVEL_SCHED CPUS=1 -j<br>
> make SCHED_POLICY=MULTILEVEL_SCHED CPUS=1 -j fs.img<br>
> 1. mlfq scheduler, MLFQ_K = 5 CPUS = 1 선택 시<br>
> make SCHED_POLICY=MLFQ_SCHED MLFQ_K=5 CPUS=1 -j<br>
> make SCHED_POLICY=MLFQ_SCHED MLFQ_K=5 CPUS=1 -j fs.img<br>

 

***
## MULTILEVEL QUEUE SCHEDULER<br>
### Design and Implementation<br><br>
과제에서 요구하는 동작은 다음과 같았다.<br><br>
1. 기본적으로 process id가 짝수인 프로세스 (이후 even process로 기술한다.) 를 우선적으로 실행한다.<br>여기서 even process들은 round robin scheduler를 사용한다.
1. 실행할 even process가 없을 경우, process id가 홀수인 프로세스(이후 odd process로 기술한다.)를 실행한다.<br>여기서 odd process들은 FCFS scheduler를 사용한다.
<br><br>

여기서 필자는 `scheduler()`의 내용만 수정해서 Multilevel Queue를 구현했다.<br>
기존의 `scheduler()`가 round robin이었기에 even process에 적용되는 round robin scheduler는 이 논리를 그대로 사용했다. 무한루프를 돌면서, 매 루프마다 `ptable`을 순환하며 `RUNNABLE`한 프로세스만 순서대로 실행하면 되었다. 여기서 timer interrupt가 들어올 때마다, 즉 `tick`이 하나 증가할 때마다 실행하는 다음 even process를 찾는 과정을 반복했다.<br>
하지만 odd process를 스케줄링하는 것은 FCFS 방식이며, 이는 기존 코드에 구현되어 있지 않기에, 새로 구현했다. 기본적으로 먼저 생성된 프로세스가 process id가 작기 때문에 process id만 가지고도 FCFS는 구현할 수 있다. 위의 round robin과 마찬가지로, `ptable`을 순환하면서 `RUNNABLE`한 odd process를 확인하며, 현재 잡고 있는 odd process보다 process id가 작으면 실행할 프로세스를 교체하고, 한번 순환이 끝나면 그 odd process를 실행하는 것으로 FCFS를 구현했다.<br>
이제 가장 중요한 것은 Multilevel Queue의 구현인데, 조금은 단순한 방식으로 구현했다. 간단하게 설명하자면,<br><br>
1. 무한 루프를 돌면서 매 루프마다 다음 과정을 수행한다.
    1. 해당 루프에서 even process가 실행되었는지를 저장하는 `executedEven`을 0으로 초기화한다.<br>또한 현재 `ptable`에서 가장 process id가 작은 odd process를 저장하는 `odd` 도 0으로 초기화한다.
    1. `ptable`을 순환하며 process id (`RUNNABLE`할 경우에만) 에 따라 두가지 작업을 수행한다.<br>- even process : 해당 프로세스를 실행하고 `executedEven`을 1로 바꾼다.<br>- odd process : 현재 `odd`와 비교해서 pid가 더 작다면 `odd`를 이 프로세스로 교체한다.
    1. 순환이 끝났을 때, `executedEven`이 0이며, `odd`가 0이 아니라면, 즉 even process가 실행되지 않았고, odd process가 존재한다면 `odd`에 저장된 프로세스를 실행한다.
1. 한 루프가 끝나면, 바로 다음 루프로 넘어간다.

<br>
이 과정이 정당한 이유는 다음과 같다. 한 루프가 돌았을 때, even process가 실행된 적이 있다면, 이는 `even process`가 아직 `ptable`에 남았을 수도 있다는 것을 의미한다. 그렇기에 odd process를 실행하면 안된다. 하지만, 한 루프를 돌아도 even process가 실행된 적이 없다면, 적어도 그 순간에는 `ptable`에 even process가 없다는 것을 의미한다. 그렇기에 odd process를 실행해도 무방해진다. 이 방식은 odd process를 실행하기 위해 무조건 `ptable`을 한바퀴 돌아야 한다는 단점이 있지만, 실제로 odd process만 쌓여있을 경우가 그리 많지는 않을 것이라 생각하기 때문에 무방할 것이라 생각한다.

### Execution Result <br>
기본적으로 제공된 ml_test.c를 사용했다.<br><br>
1. Test #1<br>
그냥 4개의 프로세스가 돌아가는 테스트이다.<br>
even process인 4, 6은 번갈아가면서 실행되는 것을 볼 수 있고, (round robin이기에 출력이 조금 꼬였다.)<br>
odd process인 5, 7은 순서대로 실행되는 것을 볼 수 있다.(odd process를 고르는데 매번 `ptable` 전체를 탐색하기 때문에, 출력이 꼬이지 않을 정도의 delay가 생겼다.)
![ml_test1](/uploads/657208968bf7c208d1656ef41d208fed/ml_test1.JPG)
1. Test #2<br>
모든 프로세스가 `yield`를 반복하는 테스트이다.
even process인 8과 10은 서로 번갈아가면서 실행하게 되면서 우선적으로 실행이 끝나고, (실제로 두 출력이 거의 동시에 발생했다.)<br>
odd process인 9와 11또한 8과 10이 끝난 후 약간의 시간이 지나고, 거의 동시에 끝나는 것을 볼 수 있었다. 위에서도 언급했지만, odd 프로세스를 한번 실행하기 위해 무조건 `ptable` 전체를 탐색하기 때문에 아무래도 8과 10이 끝나고 나서 시간이 걸리는 것으로 판단했다.
![ml_test2](/uploads/fab6408be006ccf5a130ede2bb6e23b0/ml_test2.JPG)
1. Test #3<br>
모든 프로세스가 sleep을 반복하는 테스트이다.<br>
`yield`와는 달리, `sleep`은 프로세스의 `state`를 `SLEEPING`으로 만들기에, 스케줄링의 대상에서 벗어나게 만든다. 따라서 결과적으론 모든 프로세스가 한번씩 실행되는 루프를 보이게 되며, 한 루프 안에서는 even process가 우선적으로 실행되었다.
![ml_test3](/uploads/f5c2271702d28a28e0af7332da51c265/ml_test3.JPG)

### Trouble Shooting<br>
그리 어려운 구현이 아니라 문제가 많지는 않았다. 하지만 초반에 xv6의 구조를 덜 이해해서 생긴 문제가 있었다. 명령어로 xv6을 실행하면 `initcode`라는 1번 프로세스가 동작하고 이후에 `init`이라는 2번 프로세스가 실행이 되는데, 이 프로세스들이 동작을 끝내야 xv6 가 user program을 실행할 수 있었다. 이때 내 구현은 의미없는 `ptable` 순회의 횟수를 세는 변수 `cnt`를 만들고 이 변수가 `NPROC`과 같아지면 odd process를 실행하는 방식이었는데 여기서 `cnt`를 다시 0으로 초기화하지 않아서 딱 한 틱만 `initcode`가 실행되고 무한루프가 발생하는 문제가 생겼다. 하지만 `cnt`를 사용하는 방식은 `cnt`를 언제 다시 0으로 초기화할지 모호한 부분이 있어서 위에서 언급한 구현을 시도했다.<br>
아이디어를 구상할 수 있었던 것은, 기본적으로 `NPROC`까지 `cnt`를 세었던 것이 한바퀴를 다 돌았나에 대한 저장이었는데, 이를 굳이 딱 한바퀴에 맞춰야 할까라는 의문이 들어서였다. 그냥 `NPROC` 이상의 프로세스를 확인해도 even process가 없다면 odd process를 실행해도 무방하지 않을까? 하는 의문이 들었고, 이는 `cnt`를 유지하지 않고, 단순히 루프를 한번 더 돌리는 방식의 구현으로 돌아왔다.


***
## MLFQ SCHEDULER<br>
### Design and Implementation<br><br>
과제에서 요구하는 동작은 다음과 같았다.<br><br>
1. 기본적으로는 레벨이 높은 프로세스가 우선적으로 실행된다.
1. 같을 레벨의 프로세스들 중에서는 이미 실행되었는데 아직 끝나지 않은 프로세스를 실행한다. 만약 없다면, priority가 가장 높은 프로세스를 선택한다.
1. 맨 마지막 레벨까지 내려갔음에도 실행이 끝나지 않았다면, priority boosting을 기다린다.
1. 100틱마다, 혹은 실행할 프로세스가 존재하지 않았다면 모든 프로세스를 레벨 0으로 올린다.
<br><br>

여기서 필자는 `scheduler()`, `yield()`, `sleep()`, `trap()`의 함수를 수정하고, `struct proc`과 `ptable`에 새로운 field를 추가함으로써 MLFQ를 구현했다.<br>
우선 `struct proc`에는 해당 프로세스가 속한 queue의 레벨을 의미하는 `lvl`, 해당 프로세스의 우선순위를 의미하는 `priority`, 해당 프로세스의 time quantum을 의미하는 `tq`가 추가되었다. 또한 `ptable`에는 priority boosting을 발생시키기 위한 기준인 `boost`가 추가되었다. <br>
추가된 함수도 있는데 다음과 같다.
- `getlev()`<br>단순히 현재 프로세스의 `lvl`을 return한다.
- `setpriority()`<br>`ptable`전체를 보면서, 해당 `pid`의 프로세스를 찾고, 그 프로세스의 `ppid`와 현재 pid가 같은지를 확인한 뒤, 맞다면 해당 프로세스의 priority를 주어진 값으로 바꾼다. 여기서 priority가 [0, 10]의 범위를 벗어나면 -2를, 해당하는 프로세스가 없다면 -1을, 모든 연산이 성공하면 0을 return한다.
- `update_tq()`<br>timer interrupt가 들어올 때마다 프로세스의 time quantum과 `ptable`의 `boost`를 업데이트하기 위해 만든 함수이다. `ptable`에서 현재 `RUNNING`상태인 프로세스의 tq를 하나 늘리고, `ptable`의 `boost`도 하나 늘린다. 이 함수는 `trap()`에서 받은 interrupt가 timer interrupt일 때 호출된다.
<br><br>

`scheduler()`의 동작은 다음과 같다.
1. 무한루프를 돌면서 매 루프마다 다음 과정을 수행한다.
    1. 이번 루프에서 실행할 프로세스를 의미하는 `now`를 0으로 초기화한다.
    1. `ptable`을 돌면서 다음 과정을 수행한다. 여기서 `RUNNABLE`하지 않거나, `lvl`이 `MLFQ_K`인 경우(마지막 레벨에서 실행되어도 프로세스가 종료되지 못한 경우)는 제외된다.
        - 아직 정해진 `now`가 없거나, `now`보다 지금 보는 프로세스의 `lvl`이 높으면 `now`를 교체한다.
        - `now`와 지금 보는 프로세스의 `lvl`이 같을때는,<br>
지금 보는 프로세스가 이미 실행 도중이었거나(`tq`가 0이 아니라는 것은 실행 중이었다는 걸 의미한다.),<br>
`now`가 아직 실행되지 않았으면서 지금 보는 프로세스보다 `priority`가 낮다면, `now`를 교체한다.
    1. `ptable`을 다 돌고 난 후, `now`가 결정되었다면 `now`를 실행한다.
    1. `now`가 결정되지 않았거나(실행할 프로세스가 없다는 것을 의미한다.), `boost`가 100을 넘어가면, 다시 모든 `ptable`을 돌면서 모든 프로세스의 `lvl`과 `tq`를 0으로 초기화한다. 
1. 한 루프가 끝나면 다시 다음 루프로 넘어간다.
<br><br>

또한 `trap()`에서 timer interrupt를 처리하는 곳에서는 우선 `update_tq()`를 호출하고, 이후 현재 프로세스의 time quantum이 모두 소진되었다고 판단하면 그 프로세스의 레벨을 하나 늘렸다.<br>

`yield()`와 `sleep()`는 기존 코드를 유지하고, 유저가 부르게 되는 system call인 `sys_yield()`와 `sys_sleep()`에는 현재 프로세스의 `lvl`과 `tq`를 0으로 초기화하는 코드를 추가했다.<br>

이 과정이 정당한 이유는 다음과 같다. 기본적으로 매 루프마다 실행할 프로세스를 하나 골라오는 방식인데, 그 기준은 다음과 같다.
>
아직 정해진 `now`가 없거나, `now`보다 지금 보는 프로세스의 `lvl`이 높으면 `now`를 교체한다.<br>
`now`와 지금 보는 프로세스의 `lvl`이 같을때는,<br>
지금 보는 프로세스가 이미 실행 도중이었거나, `now`가 아직 실행되지 않았으면서 지금 보는 프로세스보다 `priority`가 낮다면, `now`를 교체한다.
>

<br>
이 기준을 보면 우선적으로 `lvl`이 높은 프로세스를 가져오고, 그다음으로는 이미 실행 중인 프로세스, 그 다음으로 `priority`를 가져온다는 것을 알 수 있다. 즉, 이 과정에서 이미 실행 중인 프로세스는 `setpriority()`가 중간에 호출되어서 본인의 우선순위가 최상이 아니더라도 이어서 실행되기 때문에 time quantum을 끊기지 않고 모두 사용하게 되고, 만약 실행되던 프로세스가 없다면 가장 레벨이 높고, 그 중 가장 우선순위가 높은 프로세스가 선택된다고 할 수 있다. 또한 프로세스의 `lvl`이 높아지면서 결국은 `MLFQ_K`에 도달하게 되는데, 이때는 마지막 큐에서 실행이 되었음에도 프로세스가 종료되지 못했다는 의미이므로, 선정 대상에서 벗어난다. 물론 이 방식은 프로세스를 한번 실행할 때마다 모든 `ptable`을 순회해야 한다는 오버헤드가 있지만, 그정도는 1ms 안에 수행되기 때문에 무방하다고 생각한다.

### Execution Result <br>
기본적으로 제공된 mlfq_test.c를 사용했다. MLFQ의 모습을 명확히 확인하기 위해 `MLFQ_K`는 5로 설정했다.<br><br>
1. Test #1<br>
단순히 프로세스 4개가 올라가서 실행되는 테스트이다.<br>
대체로 비슷한 시간에 다음 레벨로 내려가는 것을 볼 수 있다. 또한 매 프로세스가 선정될 때마다 모든 `ptable`을 돌게 되기 때문에 약간의 지연이 생겨 출력이 꼬이지 않았다.
![mlfq_test1](/uploads/fae091c5f2d7c38f70c13d1d2b5e78c2/mlfq_test1.JPG)
1. Test #2<br>
프로세스의 우선순위를 `pid`에 비례하게 설정한 테스트이다.<br>
Test #1에서는 대체로 낮은 `pid`의 프로세스가 일찍 끝나는 모습을 보였는데, 여기에서는 프로세스의 우선순위가 모두 다르고, `pid`와 비례하기 때문에 `pid`가 높은 프로세스가 대체로 빨리 끝나는 것을 볼 수 있다.
![mlfq_test2](/uploads/a841371916f58e70802443b8e7e28988/mlfq_test2.JPG)
1. Test #3과 Test #4<br>
모든 프로세스가 반복적으로 `yield()` 혹은 `sleep()`를 호출하는 테스트이다.<br>
유저 시스템 콜 `yield()`와 `sleep()` 모두 무조건 프로세스의 `lvl`을 0으로 올리기 때문에, L0이외의 카운트가 모두 0인 것을 확인할 수 있다. 또한 Test #2 처럼 `pid`에 비례하게 우선순위를 설정했기에, `pid`가 큰 프로세스가 무조건 빨리 끝나게 된다.
![mlfq_test34](/uploads/693e93db4e2d4055bf58164915e5a34d/mlfq_test34.JPG)
1. Test #5<br>
모든 프로세스가 `lvl`의 하한선을 정해놓고, 그 하한선을 넘어가면 다시 0으로 올라가는 테스트이다.<br>
하한선이 넘어가면 바로 `yield()`를 호출하지만, 이 또한 프로세스의 일부이므로, 하한선 바로 아래의 `lvl`도 어쨌든 카운트는 된다. 하지만 정말 잠깐 실행되고 끝나기에 거의 기록되지 않는 것을 볼 수 있다. 또한, 하한선이 높은 프로세스가 우선적으로 끝날 수밖에 없기 때문에 `pid`가 작은 프로세스가 먼저 종료되게 된다.
![mlfq_test5](/uploads/8f5667d93c6ead590764e58011a6bc49/mlfq_test5.JPG)
1. Test #6<br>
단순히 `setpriority()`의 return값을 보는 테스트이다. 기본적으로 `setpriority()`가 제대로 작동하지 않는다면 위의 테스트도 제대로 작동하지 않을 것이기 때문에 정확하게는 `setpriority()`가 exception을 잘 잡아내는지에 대한 테스트가 될 것이다. 단순히 done 한 문장만 출력되기 때문에 스크린샷은 생략하도록 하겠다.

### Trouble Shooting<br>
처음에는 xv6 내부 코드에서 실행되는 `yield()`에서 직접 프로세스의 `lvl`을 0으로 설정하도록 구현을 진행했다. 하지만, `trap()`에서 timer interrupt를 만날 때마다 무조건 `yield()`를 호출하기 때문에, 이러한 구현은 결과적으로 모든 프로세스가 레벨 0에 있도록 강제하는 코드가 되었다. 여기서 유저 시스템 콜의 wrapper 함수가 추가 동작을 해야 한다는 것을 이해했고, 기존 실습 practice에서 만들어둔 `sys_yield()`를 수정해서 유저가 `yield()`를 호출해야만 `lvl`이 0이 될 수 있도록 했다.
