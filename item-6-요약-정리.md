#Item 6 : auto의 추론이 원하는 것과 다른 경우를 조심해라

### 특수한 벡터 ```std::vector<bool>```  
```std::vector<T>```는 확장가능한 배열 템플릿 클래스로   
임의의 타입 T에 대한 연속적인 배열을 만들어준다.  
그런데 T가 bool 인 경우 메모리 낭비를 막기 위하여   
특수하게 다른 형태로 구현된다.   
```std::vector<bool>```은 각 원소들을 하나의 비트로 표현하고   
연속된 비트로 bool의 배열을 만들어 준다.    

일반적인 벡터 ```std::vector<T>```의 ```operator[]```의 리턴 형식은 ```T&```이다.  
그러나 C++ 에서 하나의 비트에 대한 참조가 불가능하기 때문에   
일반적인 방법으로는 배열의 원소에 접근하는 것이 어렵다.    
이 해결을 위해 마치 bool&처럼 작동하는 프록시 오브젝트  
```std::vector<bool>::reference```가 사용된다.    

### bool&처럼 작동하는 ```std::vector<bool>::reference```
* bool에 대한 암묵적 형변환
```c++
   //예제 코드
   std::vector<bool> features(const Widget& w); //std::vector<bool>을 리턴하는 함수
   ...
   Widget w;
   bool highPriority1 = features(w)[5]; //bool을 활용하는 경우
   auto highPriority2 = features(w)[5]; //auto를 활용하는 경우
   ...
```
``highPriority1``은 ``features(w)[5]``에 의해 초기화 된다.  
먼저 ``std::vector<bool>``타입인 ``features(w)``의``operator[]``가 호출되고  
``std::vector<bool>::reference``를 리턴한다. 그리고 ``bool highPriority1`` 를 초기화 하기위하여
``features(w)``의 5번째 비트에 해당되는 값이 bool로 형변환된다.  
