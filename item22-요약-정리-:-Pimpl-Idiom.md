# Pimpl Idiom

Pimpl(Pointer to Implementation) Idiom이란 include가 필요한 유저 define 타입의 멤버변수들을 해당 멤버변수들을 포함한 구조체의 포인터로 대체하는 방법이다. 말로 쓰면 어려워 보이니 실제 C++ 98에서 자주 사용하던 예시를 들어서 설명하도록 하겠다.

```c++
//in header Widget.h
#include <string>
#include <vector>
#include <Gadget.h>
class Widget{
public:
   Widget();
   ...
private:
   std::string name;
   std::vector<double> data;
   Gadget g1, g2, g3;
}
```

Pimpl Idiom을 사용하지 않는다면, 자주 보는 형태의 헤더파일일 것이다. 이런 형식의 헤더파일의 문제점은 헤더파일 내에서 다른 헤더파일을 include하고 있다는 것이다. #include를 사용하면 전처리기는 해당 헤더의 내용을 그대로 복사하여 집어넣는다. (최적화 하지 않는다고 가정하면) 그러면 Widget.h을 include 하는 모든 cpp 파일에 Widget.h가 include하는 모든 헤더를 포함하게 되므로 코드량이 매우 커질 것이다. 따라서 헤더에 다른 헤더를 include할수록 컴파일 시간이 늘어난다. 

또 다른 문제는 re-complie 이다. string이나 vector와 같은 표준 라이브러리 함수는 내용이 바뀔일이 별로 없지만, Gadget같은 유저 정의 클래스의 헤더는 자주 바뀔 가능성이 높다. Gadget의 내용이 바뀐다면, Widget.h를 include하는 다른 모든 파일도 같이 재컴파일 될 수 밖에 없다. 이런 문제때문에 헤더는 다른 헤더를 가능하면 include하지 않는 것이 좋다. 그래서 사용하는 것이 Pimpl Idiom이다. 
```c++
//in header Widget.h
class Widget{
public:
   Widget();
   ~Widget();
   ...
private:
   struct Impl; //Impl구조체 선언
   Impl* pImpl; //다른 멤버들이 들어갈 구조체의 포인터
}
```

include가 필요한 멤버변수들을 모아 Impl 구조체에 저장하고 그 포인터를 멤버변수로 들고 있는다. Impl구조체의 정의는 
구현파일(cpp)로 미룬다. 그러면 해당 멤버변수에 필요한 #include를 cpp에서 해주면 되기 때문에, 헤더파일에는 어떤 #include도 필요가 없다. cpp파일의 #include는 오직 해당 cpp파일에만 영향을 미치기에 컴파일 시간을 최적화 할 수 있다. Widget.cpp에서 어떻게 정의해야하는지 살펴보자.

```c++
//in implementation Widget.cpp
#include "Widget.h"
#include "Gadget.h"   // 여기에 필요한 헤더파일들 include
#include <string>
#include <vector>

Widget::Impl          //Impl구조체 정의
{ 
   std::string name;
   std::vector<double> data;
   Gadget g1, g2, g3;
};

Widget::Widget()      //pImpl을 초기화리스트에서 만들어줌
   :pImpl(new Impl())    
{};

Widget::~Widget()     //pImpl 소멸자에서 해제
{ delete pImpl; }         
```