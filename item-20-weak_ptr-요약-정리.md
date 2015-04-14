# 댕글링 체크엔 std::weak_ptr

weak_ptr은 shared_ptr과는 달리 참조 횟수에 영향을 받지 않는 스마트 포인터이다. shared_ptr에서 고민했던 내용들을 생각해보자. 어떤 포인터가 주소를 가져오는데, 참조 횟수에 영향을 미치지 않는다면, 공유 자원의 일관성을 유지하기 위해서 실제 포인터가 할 수 있는 기능들을 대부분 포기해야할 것이다. 실제로 이 포인터는 역참조가 안되고, nullptr체크도 안된다. 게다가 참조 카운터를 고려안하므로 댕글링상태에 빠지기도 쉬울 것이다.(후후..) 스스로는 뭔가 제대로된 역할을 하기 힘든 포인터이다. 이런걸 smart하다고 말하기 어려울 수 있지만, shared_ptr과 함께 쓰일때 그 진정한 스마트함을을 갖출 수 있다. 결론부터 말하자면 이 포인터는 댕글링을 체크하는데 그 스마트함을 보여준다!

### weak_ptr 활용

앞에서 말했지만 weak_ptr은 댕글링 상태를 체크할 수 있다. 방법을 아래의 코드에 기술한다.

```c++
//rc : control block의 reference count
//shared_ptr 최초 생성 rc 1
auto spw = std::make_shared<Widget>();  
//weak_ptr 생성 rc 여전히 1
std::weak_ptr<Widget> wpw(spw);         
//rc 0 Widget객체 해제되고 wpw는 dangling
spw = nullptr; 
//expired() 호출로 댕글링 체크!
if(wpw.expired())                     
...
```

하지만 이 코드에도 문제는 있다. 첫 번째 문제는 weak_ptr만으로는 댕글링 되지 않은 자원을 역참조해서 가져올 수가 없다는 점이다. 이건 weak_ptr과 쌍이 되는 shared_ptr을 사용한다면 어느정도 해결이 가능하다. 하지만 문제는 여기서 끝나지 않는다. 두 번째 문제는 공유된 자원이 경쟁상태에서 참조 회수가 변경된다면, expired 체크를 벗어난 이후에 참조횟수가 0이 되어서 댕글링된 포인터를 역참조할 가능성이 있다는 거다! 그럼 이제 우리에게 필요한 것은 atomic하게 expired 체크를 하는 동시에 포인터가 가리키는 자원을 바로 역참조해서 가져오는 동작이다. weak_ptr은 이 동작을 두 가지 방법으로 지원한다.

```c++
//방법 1.
//weak_ptr의 lock 메소드를 호출
//expired되었다면 null을 리턴하고 
//사용가능하면 해당 자원의 shared_ptr을 리턴!
std::shared_ptr<Widget> spw1 = wpw.lock(); 
//auto로 사용 가능
auto spw2 = wpw.lock(); 

//방법 2.
//shared_ptr의 weak_ptr을 사용한 생성자를 호출
//expired된 weak_ptr인 경우 std::bad_weak_ptr예외가 throw
std::shared_ptr<Widget> spw3(wpw);
```

