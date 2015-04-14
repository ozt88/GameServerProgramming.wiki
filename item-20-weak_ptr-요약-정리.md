# 댕글링 체크엔 std::weak_ptr

weak_ptr은 shared_ptr과는 달리 참조 횟수에 영향을 받지 않는 스마트 포인터이다. shared_ptr에서 고민했던 내용들을 생각해보자. 어떤 포인터가 주소를 가져오는데, 참조 횟수에 영향을 미치지 않는다면, 공유 자원의 일관성을 유지하기 위해서 실제 포인터가 할 수 있는 기능들을 대부분 포기해야할 것이다. 실제로 이 포인터는 역참조가 안되고, nullptr체크도 안된다. 게다가 참조 카운터를 고려안하므로 댕글링상태에 빠지기도 쉬울 것이다.(후후..) 스스로는 뭔가 제대로된 역할을 하기 힘든 포인터이다. 이런걸 smart하다고 말하기 어려울 수 있지만, shared_ptr과 함께 쓰일때 그 진정한 스마트함을을 갖출 수 있다. 결론부터 말하자면 이 포인터는 댕글링을 체크하는데 그 스마트함을 보여준다!

### weak_ptr 활용예

```c++
//rc : control block의 reference count
auto spw = std::make_shared<Widget>();  //shared_ptr 최초 생성 rc 1
std::weak_ptr<Widget> wpw(spw); //weak_ptr 생성 rc 여전히 1
spw = nullptr; //rc 0 Widget객체 해제되고 wpw는 dangling
```