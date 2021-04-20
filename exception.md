## 예외
#### 사용자의 잘못된 조작 또는 개발자의 잘못된 코딩으로 인해 발생하는 프로그램 오류
> 예외 처리를 통해 프로그램을 종료하지 않고 정상 실행 상태가 유지되도록 할 수 있다.  

***
### 일반 예외
컴파일러 체크 예외라고도 한다.    
> 프로그램 실행 시 예외가 발생할 가능성이 높기 때문에 자바 소스를 컴파일하는 과정에서 해당 예외 처리 코드가 있는지 검사,  
만약 예외 처리 코드가 없다면 컴파일 오류 발생

### 실행 예외
컴파일러 넌 체크 예외라고도 한다.  
> 실행 시 예측할 수 없이 갑자기 발생하기 때문에 컴파일하는 과정에서 예외 처리 코드가 있는지 검사하지 않는다.
* Null Pointer Exception  
: 객체 참조가 없는 상태, 즉 null 값을 갖는 참조 변수로 객체 접근 연산자인 도트(.)를 사용했을 때 발생한다.  
(객체가 없는 상태에서 객체를 사용하려는 상황에서 예외 발생 : java.lang.NullPointerException)
* ArrayIndexOutOfBoundsException  
: 배열에서 인덱스 범위를 초과할 경우 실행 예외(java.lang.ArrayIndexOutOfBoundException)가 발생한다.
* NumberFormatException  
: 문자를 숫자로 변환하는 경우, 숫자로 변환될 수 없는 문자가 포함되어 있다면 실행 예외(java.lang.NumberFormatException)를 발생시킨다.  
* ClassCastException  
: 타입 변환은 상위 클래스와 하위 클래스 간에 발생하고 구현 클래스와 인터페이스 간에도 발생한다.  
이러한 관계가 아니라면 클래스는 다른 타입으로 발생할 수 없기 때문에 ClassCastException이 발생한다.  
(ClassCastException을 발생시키지 않으려면 타입 변환 전에 변환이 가능한지 instanceof 연산자로 확인.)

***
  
자바는 예외를 클래스로 관리하며 JVM은 프로그램을 실행하는 도중에 예외가 발생하면 해당 예외 클래스로 객체를 생성한다.  
모든 예외 클래스는 java.lang.Exception 클래스를 상속받는다.  
* 일반 예외와 실행 예외 클래스는 RuntimeException 클래스를 기준으로 구별한다.
RuntimeException의 하위 클래스가 아니면 일반 예외 클래스이고, 하위 클래스이면 실행 예외 클래스이다.  
```클래스 상속 관계에서 부모에 RuntimeException이 있다면 실행 예외 클래스이다.```