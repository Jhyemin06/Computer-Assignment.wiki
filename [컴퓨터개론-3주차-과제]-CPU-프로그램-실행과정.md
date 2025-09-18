# CPU
* CPU(Central Processing Unit): 수십억개의 트랜지스터들의 모여 컴퓨터의 프로그램을 실행시킬 수 있게 명령어를 처리하는 연산과정

# Register
* Register: CPU에 있어 꼭 필요한 고속처리장치
* 구성요소
  + Program Counter Register(PCR)/프로그램 카운터



  + 메모리 주소


  + Memory Buffer Register or Memory Data Register(MBR or MDR) /메모리 버퍼  or 메모리 데이터


  + 명령어 레지스터


  + 제어장치


  + 누산기


  + ALU()



# 연산 과정
1. Fetch(인출)


2. Decode(해석)


3. Excution(실행)


4. 결과

# 전처리 과정(단순 메모)  

CPU란 mosfet 트랜지스터가 약 수십억 개 들어가 데이터를 입력받고 연산을 수행하는 것이라 말할수 있습니다.
cpu의 실행과정을 이해하기 쉽게 먼저 알면 좋은 개념을 소개하겠습니다.
먼저, Register(레지스터)는 cpu 내에 위치해 데이터를 일시적으로 저장하고 처리하는 고속의 작은 저장공간입니다./cpu 사용에 있어 꼭 존재해야 합니다.
총 6개의 레지스터를 알아보겠습니다.
# Register
1) Program Counter Register(프로그램 카운터 레지스터): 다음 레지스터를 위해 메모리 주소를 불러들여 보관하는 역할

2) Memory account Register(메모리 주소 레지스터): 1)에서 주소를 확인 후 해당 메모리를 찾아 다음 레지스터로 옮겨주는 역할

3) Memory Buffer Register(메모리 버퍼 레지스터): 2)로 인해 들어온 주소를 메모리를 일시적으로 저장하며 명령과 연산을 구분해주어 다음 레지스터로 넘기는 역할

4) Instruction Register(명령어 레지스터): 3)으로 부터 넘겨받은 명령어를 일시적으로 보관 후 5)로 보내주는 역할

5) Accumulator Register(누산기): 명령에 따라 연산을 수행 후 연산값, 중간값ㅇ을 일시적으로 저장 후 3)레지스터로 이동시켜 역할을 반복 시킨다

6) Control unit Register(명렁어 레지스터): 4)로 부터 명령을 각 레지스터로 주며 실행시키는 역할을 수행한다

이때 ALU 는 이 과정에서 연산할 값을 들 받아 저장한 후 메모리들을 연산시켜 최종 원하는 값(결과)을/를 배출시킨다
1)부터 6)까지의 과정을 인출,해석,실행,저장 단계로 최종 결과를 받기 위해 반복하게 되어 cpu가 실행된다
