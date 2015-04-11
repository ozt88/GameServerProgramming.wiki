### Event Handling Pattern

I/O 이벤트 통지방식의 기본을 배웠다. 좀더 깊은 이해를 위해 원론적인 부분을 생각할 시간이 필요하다.
[이벤트 핸들링 패턴](http://www.cs.wustl.edu/~schmidt/POSA/POSA2/event-patterns.html)을 보면서
그 내용을 따라가 보자. 우선 이벤트 핸들링에는 몇 가지 주요 동작이 있다. 

* 이벤트 핸들링을 위한 객체들을 초기화(Intiate)하고, 
* 여러 통로에서 들어오는 이벤트들을 수신(recieve)하고, 
* 이벤트들을 대응할 객체별로 분할하고(demultiplex), 
* 개체에게 이벤트를 발송(dispatch)해서, 
* 그 개체가 이벤트에 걸맞는 작업을 수행(process events)한다.

이 일련의 동작으로 동시다발적으로 들어오는 각각의 입력에 대해서 적절한 대응을 수행할 수 있다. 
문제는 이런 동작들을 컴퓨터에서 어떻게 구현할지 모르겠다는 거다.

### Reactor 패턴

reactor는 이벤트에 반응하는 객체이다. 이벤트가 발생하길 기다리고, 
이벤트가 발생하면 event handler에게 이벤트를 발송한다. 
따로 application에서 event를 대기하고 분할하는 작업을 하지 않아도 동작할 수 있기 때문에 
이벤트 multiplexing을 구현하는데 좋은 구조이다. 그 동작 구조를 위의 형식에 맞춰서 설명해본다.

* 이벤트에 반응하는 reactor를 만들고 reactor에 이벤트를 처리할 event handler들을 등록한다. (initiate)
* reactor는 이벤트가 발생하기를 기다린다. (receive)
* 이벤트가 발생하면 이벤트를 처리할 event handler단위로 분할한다.(demultiplex)
* 분할된 이벤트를 해당 event handler에게 발송한다.(dispatch)
* event handler에 알맞은 method를 사용하여 이벤트를 처리한다 (process event)

reactor 형 I/O 통지모델은 직접 I/O 이벤트를 대기하는 동기형 multiplex 통지모델이다. select나 epoll, WSAEventSelect 등이 이에 해당한다. 그중에서 epoll이 위의 패턴을 설명하기 편한 사례이다. 
파일 디스크립터를 등록받아 FD별로 event handler를 만들고, wait 호출로 이벤트 대기상태에 있다가, 이벤트가 발생하면 바로 연결한 event handler에 등록된 fd와 이벤트 종류들을 포함한 이벤트 구조체를 리턴한다. 그럼 사용자는 해당 구조체에 알맞은 함수를 사용하여 이벤트를 처리한다. 

리엑터 패턴에서 리엑터는 등록된 이벤트 핸들러들을 들고 관리해야한다. 때문에 가지고 있을 수 있는 이벤트 핸들러 개수가 제한된다. select에서 FD_SET의 개수가 제한되는 것도 이런 문제라고 생각한다. 동시에 수많은 I/O 요청이 발생하는 경우 이벤트 핸들러가 엄청 많아지는데 그때 각각을 관리하게 되면 성능이 눈에 띄게 성능이 저하될 것이다. 만약 관리할 수 있는 범위를 넘게 되어버리면 서버가 터져버릴 지도 모른다!

### Proactor 패턴

