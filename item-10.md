# Item 10 : enum 말고 enum class 씁시다.

###enum을 선언하면 enum값들은 모두 전역 변수가 된다.  
그래서 C++98에서부터 사용되던 enum은 unscoped enum이라고 부른다.  
```c++
enum Color{ black, white, red };
...
auto white = false; //white가 이미 사용중인 변수 명이기 때문에 에러발생
```

이런 무분별한 영역 침범을 막기 위해서 c++11 부터   
분명한 영역을 설정하는 이른바 scoped enum을 지원하게 되었다.  
```c++
enum class Color{black, white, red}; //선언시 enum class로 선언
...
auto white = false;    //문제없이 동작한다.
Color c = white;       //영역설정이 안되어있으므로 에러
Color c = Color::white //이렇게 쓴다.
auto c = Color::white  //auto 추론도 문제없이 작동
```

###기존의 enum은 정수형으로 마구잡이 형변환 되었다.  
enum의 의미와는 동떨어진 연산을 사용할 가능성이 있었다.
```c++
enum Color { black, white, red }; //옛 enum쓰기
std::vector<std::size_t>
  primeFactors(std::size_t x);    //소인수들을 리턴하는 함수.

Color c = red;
...
if(c < 14.5){                     //색깔을 double과 비교하면??
   auto factor = primeFactor(c);  //색깔의 소인수들을 구한다??
...
}
```
하지만 enum class를 쓰면 위와같은 암묵적 형변환들을 금지할 수 있다.  
enum class는 따로 형변환을 하지 않는 이상 반드시 enum으로 사용하게 한다.
```c++
enum class Color { black, white, red }; //새 enum쓰기
std::vector<std::size_t>
  primeFactors(std::size_t x);    //소인수들을 리턴하는 함수.

Color c = red;
...
if(c < 14.5){                     //에러 발생
   auto factor = primeFactor(c);  //에러 발생
...
}

if(static_cast<double>(c) < 14.5){
   auto factor = primeFactor(static_cast<std::size_t>(c));
...                               //번거롭지만 이렇게 써서 안정성을 높일 수 있다.
}
```
###enum은 전방선언이 안된다.
정확하게 말하면 안되었다. 약간의 추가적인 작업을 통해 C++11부터는 unscoped enum들도 전방선언이 가능하다.  
일단 이 문제의 근원은 기존 enum의 타입이 때에따라 달라진다는 것이다.   
```c++
enum Color{black, white, red}; //필요 표현량이 적으므로 complier는 Color를 char로 취급한다.

enum Status { good = 0,
              failed = 1,
              incomplete = 100,
              corrupt = 200,
              indeterminate = 0xFFFFFFFF
            };                 //필요 표현범위가 0~0xFFFFFFFF 이므로 Status는 int타입으로 취급한다.
```
메모리 최적화를 위하여 컴파일러가 해당 enum에 필요한 최소 타입을 설정하여 enum을 취급하므로
안에 들어가는 enumerator들을 파악하기전에 enum을 선언할 수 없는 것이다.  
enum의 타입이 컴파일러에 의존하므로, enum의 내용이 변경되면 컴파일러가 다시 enum의 타입을 추론해야하는 문제가 발생한다.    
만일 enum이 많은 파일이 include하는 헤더에 정의되어 있을때, enum값 하나만 바꿔도 거의 전체를 다시 빌드해야할수 있다.  
```c++
enum Status { good = 0,
              failed = 1,
              incomplete = 100,
              corrupt = 200,
              audited = 500, //위의 enum Status에서 값하나 추가되었을 뿐인데... 타입변환도 필요없는 부분...
              indeterminate = 0xFFFFFFFF
            }; //하지만 내용이 바뀌었으니 컴파일해보지 않고는 어떤 타입이 될지 알 수 없는것...
```
