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

### 실수하기 쉬운 오버라이딩 규칙들 
이러한 형태의 오버라이딩은 수많은 조건이 충족되어야만 성립된다.
* 부모 클래스의 함수가 virtual일 것
* 함수 이름이 반드시 같아야 할 것(소멸자 제외).
* 함수 인자의 타입이 반드시 같아야 할 것.
* 함수의 상수성이 일치해야 할 것.
* 리턴 타입과 예외 지정이 호환가능해야 할 것.  
* 함수의 reference qualifier(차후 설명)가 동일할 것.(C++11부터 적용)

이 수 많은 조건을 항상 충족시키는 것은 쉽지 않은 일이다.
```c++
class Base{
public:
   virtual void mf1() const;
   virtual void mf2(int x);
   virtual void mf3() &;
   void mf4() const;
};
class Derived{
public:
   virtual void mf1();              //상수성이 다름
   virtual void mf2(unsigned int x);//인자 타입 다름
   virtual void mf3() &&;           //reference qualifier 다름
   void mf4() const;                //virtual 없음
};
```
컴파일러가 바로 경고를 날려주니 걱정없다고 말하는 사람도 있을지 모른다. 하지만 필자가 체크해본 결과 컴파일러가 이런 문제를 제대로 체크하지 못했다고 한다. 실수를 막아주는 분명한 제약이 필요하다.

### C++ 11의 override선언으로 오버라이딩 제약을 걸 수 있다.
override선언은 오버라이딩한 해당 함수가 부모로부터 상속받을 수 있는 것인지 체크한다. 만약 체크에 실패하면 "재정의 지정자 'override'가 있는 메서드가 기본 클래스 메서드를 재정의하지 않았습니다."라는 컴파일 에러 메시지를 받을 수 있다. 상속받는 멤버함수임을 선언하여 제약을 거는 것으로 안전한 오버라이딩을 가능하게 한다.

```c++
class Derived:public Base{
   virtual void mf1() override;                  //컴파일 error
   virtual void mf2(unsigned int x) override;    //컴파일 error
   virtual void mf3() & override;                //오버라이딩 성공 코드
   void mf4() const override;                    //override선언하면 virtual도 겸한다. 성공 코드
};
```

