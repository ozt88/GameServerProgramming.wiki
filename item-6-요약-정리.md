#Item 6 : auto를 쓰면 안되는 경우

### 1. ```c++std::vector<bool>``` 의 원소  
std::vector'<T>는 확장가능한 배열 템플릿 클래스로 임의의 타입 T에 대한 연속적인 배열을 만들어준다.
그런데 T가 bool 인 경우 특수하게 다른 형태로 구현된다.
std::vector<bool>은 각 원소들을 하나의 비트로 표현하고 연속된 비트로 bool의 배열을 만들어 준다.
그러나 C++ 에서 하나의 비트에 대한 참조가 불가능하기 때문에 
일반적인 방법으로는 배열의 원소에 접근하는 것이 어렵다.
이 해결을 위해 일종의 프록시 오브젝트인 std::vector<bool>::reference가 사용된다.
이 오브젝트는 bool&처럼 동작
std::vector<bool>의 operator[]의 리턴형식이
