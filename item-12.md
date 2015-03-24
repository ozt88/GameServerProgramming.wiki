#Item 12: 오버라이딩 함수에 override를 선언하자.
다형성의 핵심적인 기능중 하나는 부모클래스의 동작을 자식클래스가 오버라이딩 할 수 있다는 것이다. 
```c++
class Base{
public:
   virtual void doWork(); //virtual로 선언한뒤...
...
};
class Derived: public Base{
public:
    virtual void doWork(); //오버라이딩!
...
};

std::unique_ptr<Base> upd = 
   std::make_unique<Derived>(); //unique_ptr에서 정적 포인터는 Base, 
                                //동적 포인터는 Derived로 만드는 방법
upd->doWork(); //동적 바인딩을 통해 Derived 객체의 doWork가 실행된다.
```
