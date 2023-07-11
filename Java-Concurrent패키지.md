# Concurrent패키지
## java.util.concurrent 패키지
java.util.concurrent패키지는 Java5 에서 추가된 패키지로, 동기화가 필요한 상황에서 사용할 수 있는 다양한
유틸리티 클래스들을 제공한다. 
- Locks : 상호 배제를 사용할 수 있는 클래스를 제공한다.
- Atomic : 동기화가 되어있는 변수를 제공한다.
- Executors : 스레드 풀 생성, 스레드 생명주기 관리, Task 등룍과 실행 등을 간편하게 처리할 수 있다.
- Queue : thread-safe한 FIFO 큐를 제공한다.
  - tread-safe : 멀티 스레드 프로그래밍에서 일반적으로 어떤 변수, 혹은 객체가 여러 스레드로부터 
동시에 접근이 이루어져도 프로그램의 실행에 문제가 없는 것을 말한다.
- Synchronizers : 특수한 목적의 동기화를 처리하는 5개의 클래스를 제공한다.
  - Semaphore, CountDownLatch, CyclicBarrier, Phaser, Exchanger
