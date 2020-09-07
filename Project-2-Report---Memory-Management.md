# **Project 2 Report - ADBANCED PROCESS MANAGEMENT** <br>
2018008395 박정호<br><br>

지난 과제는 두가지 모드가 서로 관련이 없기에 아예 분리해서 위키를 작성했으나, 이번에는 모든 게 연결되어 있으므로, Project 1 과는 다소 다른 형식을 사용한다.

***
## ADMINISTRATOR MODE SYSTEM CALL<br>
### Administrator Mode<br><br>

단순히 `proc` 구조체에 `admin`이라는 변수 하나를 추가했다. 기본적으로 `allocproc()`에서 0이라고 초기화되며, `fork()`의 경우 부모의 것을 내려받는다. 추가한 시스템 콜인 `getadmin()`의 경우, 문자열을 인자로 받아서 `strncmp()`를 통해 비교한 다음, 같다면 현재 프로세스의 `admin` 를 1로 만든다. 다른 시스템 콜에서도 이 `admin`이 0이냐 1이냐를 가지고 admin mode인지를 구별한다.

### Custom Stack Size<br><br>

`exec2()`를 구현해야 하는 requirement이다. 기본적으로 `exec()`과 모두 동일하지만, process stack을 allocate하는 부분에서 그 크기를 `PGSIZE` * 2가 아닌 (`stacksize`+1) * `PGSIZE`로 하는 것으로 스택 크기를 인자로 받은 `stacksize`와 같게 했다. 할당한 stack의 크기가 다르기 때문에 `clearpteu()`하는 페이지도 `sz`-(`stacksize`+1) * `PGSIZE`가 된다.<br>
이 시스템 콜은 admin mode에서만 호출할 수 있는데, 이에 대한 구별은 `exec2()`가 아닌 `sys_exec2()`에서 진행했다. 유저가 부르는 함수는 실질적으로 `sys_exec2()`이기 때문에 여기서 차단하기로 한 것이다. 여기서 `myproc()->admin`이 0이라면 바로 -1을 return하도록 했다.

### Per-Process Memory Limit<br><br>

우선 `proc`구조체에 `memlim`이라는 int형 변수를 추가했다. 기본적으로 `allocproc()`에서 0이라고 초기화되며 `fork()`의 경우 부모의 것을 내려받는다. 추가한 시스템 콜인 `setmemorylimit()`의 경우, `pid`와 `limit`을 인자로 받아서, `ptable`을 순회하면서 `pid`에 해당하는 프로세스를 찾고, `limit`을 아래와 같은 논리로 적용한다.
- 기존 `memlim`이 0이라면 바로 `limit`을 `memlim`에 대입한다.<br>
- 기존 `memlim`이 0이 아니지만, `limit`보다 `sz`가 작다면, `limit`을 `memlim`에 대입한다.<br>

여기서 `memlim`이 0이라는 것은 제한이 없다는 것이므로, 이렇게 두가지 분기를 가지도록 했다.<br>
만약 여기서 `memlim`을 바꿀 조건이 맞지 않았거나, `limit`이 음수이거나, `pid`에 해당하는 프로세스가 존재하지 않는다면 -1을 return하도록 했다.<br>
또한 위의 `exec2()`와 마찬가지로, `sys_setmemorylimit()`에서는 `myproc()->admin`이 0이라면 `setmemorylimit()`을 호출하지 않고 바로 -1을 return하게 해서, non-admin process가 `setmemorylimit()`을 사용하지 못하게 했다.

*** 
## Shared Memory
### Design and Implementation<br><br>
shared memory를 구현하기 위해서는 우선, 소유자 프로세스가 아니더라도 다른 프로세스가 그 virtual address와 physical address를 얻어올 방법이 있어야 했다. 따라서 `allocuvm()`을 사용하지 않고, `allocproc()`과, 몇가지 함수를 추가해서 이를 구현했다. 추가한 함수의 동작은 다음과 같다.
1. `allocproc()`에서의 동작<br>
`allocproc()`에서는 process stack을 allocate하는 것과 마찬가지로, shared memory 용 페이지를 `kalloc()`을 통해 얻어와서 `proc` 구조체에 추가된 `shmem`이라는 변수에 대입했다. 
1. `getshmem()`의 동작<br>
`getshmem()`은 단순히 해당 pid를 찾아서 그 프로세스의 `shmem`을 return했다. 만약 해당 프로세스가 없다면 -1을 return했다.<br>
중요한 동작은 `sys_getshmem()`에서 이루어지는데, `getshmem()`으로 return받은 주소가 -1이 아니라면 그 주소를 `myproc()->pgdir`에 매핑하도록 `mapshmem()`을 호출한 뒤, `shmem`을 return했다. 여기서 `pid`가 `myproc()->pid`와 같다면 권한을 `PTE_U | PTE_W`로 주어서 write가 가능하도록 했고, 같지 않다면 `PTE_U`만 넘겨서 읽기만 가능하도록 했다.
1. `mapshmem()`은 기존의 `mappages()`가 static 함수라서 만들어둔 함수이다. 기존 `mappages()`함수에서 필요한 내용만 복사해서 만들어진 함수이다. 여기서 virtual address는 기존 shmem을 그대로 썼고, physical address는 V2P(shmem)으로 했다.

***
## pmanager<br><br>

기본적으로 명령어를 실행하는 것은 sh.c의 `runcmd()`의 구현을 참고했다. 또한, `main()`의 구현도 거의 그대로 사용했는데, 단지 sh.c와는 다르게 `runcmd()`의 사용에서 따로 fork를 하지 않았다. 새로운 프로세스가 필요한 경우가 execute 이외에는 딱히 없었기 때문이다. 마지막으로 exit나 list 명령어는 따로 runcmd하지 않고 바로 `main()`에서 `exit()`이나 `printallproc()`을 호출했다. `runcmd()`에서 처리되는 명령어의 동작은 다음과 같다.

1. execute<br>
새로운 프로세스를 위해 `fork()`를 사용한다. 자식 프로세스에서는 `exec2()`를 호출해서 해당 프로그램을 실행하고, 부모 프로세스는 바로 `runcmd()`의 실행을 종료하고 다시 다음 명령어를 기다린다.
1. kill<br>
단순히 명령어에 포함된 pid를 가지고 `kill()` 시스템 콜을 호출한다.
1. memlim<br>
단순히 명령어에 포함된 pid와 limit을 가지고 `setmemorylimit()`을 호출한다.

### Execution Result <br>

1. test #1 : p2_admin_test<br>
`getadmin()`의 동작이 제대로 되는지 확인하는 테스트이다. <br>필자의 학번 2018008395를 입력하면 제대로 실행이 되지만, 잘못된 문자열을 입력할 경우 모든 시스템 콜이 -1을 return하는 것을 볼 수 있다.
![p2_admin_test](/uploads/c3c34217ff2789fc8219ddd60f70af5e/p2_admin_test.JPG)

1. test #2 : p2_shmem_test<br>
`getshmem()`의 동작이 제대로 되는지 확인하는 테스트이다. <br>child process의 경우 shared memory를 읽는데 성공해서 "This is a message from the parent process" 를 출력하지만, 그 이후 `strcpy()`는 실패해서 page fault가 발생하는 것을 볼 수 있다. 반면 부모 프로세스는 다시 한 번 `strcpy()`를 수행해도 page fault 없이 정상적으로 종료되는 것을 확인할 수 있다.
![p2_shmem_test](/uploads/0d1d7f79509a3c536ccbcd7536c2352d/p2_shmem_test.JPG)

1. test #3 : pmanager<br>
이후에는 모두 pmanager를 실행하고 수행하겠다.
    1. test #3-1 : p2_stack_test<br>
재귀함수를 사용해서 stack overflow를 일으키는 테스트다. 달리 말하면 `exec2()`가 제대로 동작하는지 확인하는 테스트다.<br>
우선 스택 크기를 1로 설정할 경우 3번의 재귀호출 후 종료되는 것을 확인할 수 있다.
![p2_stack_test_1](/uploads/5892966673294ba5dcb26d9648a95f64/p2_stack_test_1.JPG)
그 다음, 스택 크기를 3으로 설정할 경우 총 11번의 재귀호출 후 종료되는 것을 확인할 수 있다.
![p2_stack_test_2](/uploads/877f754be3c322f235c8bcf75ba212e5/p2_stack_test_2.JPG)
여기서 list를 사용해서 중간중간에 프로세스의 상태를 파악하는 것도 확인할 수 있다.
    1. test #3-2 : p2_memory_test<br>
우선 위의 p2_stack_test 이후 다시 pmanager를 실행했음을 밝힌다. <br>
`malloc()`을 반복해서 호출해서 heap memory를 무한정 늘리는 테스트다. 달리 말하면, `setmemorylimit()`이 제대로 동작하는지 확인하는 테스트다.<br>
프로세스를 실행하고 중간에 memlim 7 60000을 통해 메모리 제한을 60000바이트로 제한한 것으로 인해, 프로세스가 동작 중에 할당에 실패한 것을 볼 수 있다. 또한 list로 확인한 모습에서도 memlim이 60000으로 설정된 것을 볼 수 있다.
![p2_memory_test1](/uploads/8c362e0f43f44bbbfae877cda6382f5a/p2_memory_test1.JPG)
그 다음, 다시 p2_memory_test를 실행해서 이번에는 memlim 8 20000을 입력하면 이미 20000바이트 이상 메모리로 사용하고 있어서 `setmemorylimit()`이 실패하는 것을 볼 수 있다.
![p2_memory_test2](/uploads/16f5af849b97f795c0f0fa120896afa6/p2_memory_test2.JPG)
    1. test #3-3 : pmanager 자체 기능<br>
위에서도 pmanager의 자체 명령어 execute, kill, memlim, exit, list를 모두 사용했다. 여기서 어떤 좀비 프로세스도 발생하지 않았고, 따로 어떠한 오류도 발생하지 않았다. 실제로 아래의 스크린샷을 통해 다시 pmanager를 실행했을 때 좀비 프로세스가 남아있지 않은 것을 확인할 수 있다.
![pmanager](/uploads/53566d323eb234f81f57f9bd2ee1fb14/pmanager.JPG)

### Trouble Shooting<br>
`getshmem()`의 구현에서 매핑을 어떤 방식으로 수행해야 하는지에 대한 고민이 많았다. shared memory 페이지의 생성은 어디서 하며, 그 회수는 어디서 하고, 애초에 생성 자체는 어떻게 하며, 공유를 어떤 식으로 해야 하나에 대해 많은 고민이 있었다. 따라서 기존에 유저 스택이나 가상 메모리가 어떻게 할당되고, 어떻게 회수되는지를 cscope를 이용해서 일일이 따라갔다. 결론적으로는 유저 스택의 생성/회수를 본따서 `allocproc()`에서 `kalloc()`을 사용해서 페이지를 생성하고, `wait()`에서 `kfree()`를 사용해서 다시 페이지를 회수하는 방식을 채택했다.<br>
허나 공유에 있어서 다시 문제가 생겼는데, 가상 메모리에서 pgdir에 매핑할 때 뭔가의 플래그를 같이 매핑한다는 것을 보고 아이디어를 얻었다. 결론적으로 `mappage()`에서 필요한 부분만 가져와서 `mapshmem()`을 만들었고, 아예 wrapper 함수 단에서 pid에 따라서 permission 플래그를 다르게 전달하는 방식을 채택했다. 이러한 아이디어는 `sys_sleep()`등의 시스템 콜 wrapper 함수가 기존 함수를 그냥 호출하는데에서 끝나지 않고 뭔가 별도의 동작을 수행하는 것에서 떠올린 아이디어이다. 

