# 1. Linked List Basics
## 1) Array Review
### 배열 기본
배열은 element의 집합을 저장하는 데 사용되는 가장 흔한 자료구조일 것이다. 대부분의 언어에서, 배열은 선언하기 쉽고 index number를 통해 어떤 요소들 접근하기 위한 [] 문법을 제공한다. 다음은 전형적인 배열 코드와 메모리에서 배열이 어떤 모습일지를 보여주는 예시이다. 다음 코드는 배열을 할당하고 처음 세 개의 요소에 1, 2, 3을 저장하도록 하고 나머지는 초기화하지 않은 형태이다.
~~~c++
void ArrayTest() {
    int scores[100];
    
    // operate on the elements of the scores array...
    scores[0] = 1;
    scores[1] = 2;
    scores[2] = 3;
}
~~~
다음은 메모리에서 scores 배열이 어떻게 보일 지 보여주는 그림이다. 핵심 포인트는 배열 전체가 하나의 메모리 블록처럼 할당되었다는 것이다. 배열 안의 각 요소는 배열 내에 자신만의 공간을 갖는다. 어떤 요소든 [] 문법을 통해 직접적으로 접근이 가능하다. 

![array in memory](https://user-images.githubusercontent.com/41356074/99140294-e46f4200-2683-11eb-8dac-9590d16570e0.jpg)

scores[i]와 같은 표현을 통한 배열 접근은 빠른 속도의 주소 산술 연산을 통해 이뤄진다. 즉, 요소의 주소는 배열의 시작점으로부터의 offset을 계산함으로써 얻어지기 때문에 한 번의 곱셈, 한 번의 덧셈만 필요하다.

### 배열의 단점
1. 배열의 크기는 고정되어 있다. 대부분의 경우에 이 크기는 위의 예시처럼 간단한 선언과 함께 compile time에 정해진다. 약간의 조작을 하면, 배열이 runtime에서 생성되기 전까지 크기 정하는 것을 연기할 수 있지만 그 이후에는 고정된다. 
2. 위의 단점 때문에, 대부분의 프로그래머들은 배열을 "충분히 큰" 크기로 할당한다. 편리한 방법이지만, 두 가지 단점이 있다. 먼저 대부분의 경우에 배열을 20~39%만 사용하기 때문에 나머지 70% 이상은 낭비된다. 또한, 할당해둔 메모리보다 더 많은 요소를 저장해야 하는 경우에는 코드가 작동하지 않는다. 상대적으로 큰 배열(8k bytes 이상)인 경우, 가상 메모리 시스템이 이 문제를 약간은 해결해주는데, "wasted" 요소는 접근하는 경우가 없기 때문이다.
3. (minor) 배열의 맨 앞에 새로운 요소를 삽입하는 것도 비싼 작업인데, 이는 나머지 모든 요소가 한 칸씩 옮겨져야 하기 때문이다.

## 2) What Linked Lists Look Like
연결 리스트는 각 요소를 'node'라는 각각의 메모리 블록에 따로 공간을 할당해준다. 각 노드는 두 개의 field를 가지는데, 'data' field는 요소의 type과 상관없이 요소를 저장하고 'next' field는 하나의 노드를 다음 노드와 연결하기 위한 포인터이다. 각 노드는 malloc() 호출을 통해 heap에 할당되기 때문에 free() 호출을 통해 명시적으로 메모리에서 해제되기 전까지는 메모리를 갖고 있는다. 리스트의 맨 앞은 첫 번째 노드를 가리키는 포인터이다. 

![the drawing of list](https://user-images.githubusercontent.com/41356074/99140827-7da05780-2688-11eb-84b6-dad5e6f959ba.jpg)

마지막 노드는 next field에 null 값을 가짐으로써 리스트의 마지막임을 알린다. 어떤 요소에 접근하기 위해서는 head 포인터부터 시작해서 next 포인터를 통해 따라가야 한다. 리스트에서 어떤 요소에 접근하기 위해서는 선형 시간이 걸리기 때문에 상수 시간이 소요되는 배열에 비해 느리다. 

## 3) Where does Array stored in JVM memory in Java
### Array with primitive types
![Array with primitive types in java](https://user-images.githubusercontent.com/41356074/99141081-9ad62580-268a-11eb-81dc-6829797c4b57.jpg)

### Array with reference types
![array with reference types in java](https://user-images.githubusercontent.com/41356074/99141083-9f024300-268a-11eb-8fd1-7f4ff747e937.jpg)

 