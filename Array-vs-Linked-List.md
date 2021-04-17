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


## 4) Locality of Reference & problem of linked list
cache miss를 줄이기 위해, CPU는 RAM의 주소 x에 있는 데이터를 접근하고 싶을 때 주소 x에 있는 데이터 뿐만 아니라 그 주위에 있는 데이터도 fetch한다. 이는 locality of reference, 즉 특정 메모리 위치가 특정 시간에 참조되었다면, 그 근처의 메모리 위치도 가까운 시간 내에 참조될 가능성이 높다는 가정에 의한 것이다. 그래서 CPU에 의해 실행될 데이터가 메모리 내에 서로 붙어있다면, locality of refercne를 이용하고 cache miss를 줄일 수 있다. 

array는 그 요소들이 서로 옆에 붙어있기 때문에 cache-friendly 자료구조이지만, linked list의 요소들은 메모리 내에 아무데나 위치해있다. 그래서 linked list를 iterate할 때 많은 cache miss가 발생하고 이는 성능에 overhead를 가져오게 된다.

## 5) Performance of Array vs Linked List
array에서 random-insertion, random-deletion을 할 때는 연속되는 요소들을 옮겨야 한다. 그러나 이렇게 옮기는 대상의 크기가 작을 경우, 이렇게 요소를 옮기는 것이 cache miss보다 비용이 적게 든다. 반면 각 요소의 크기가 32byte이상일 경우에는 요소들을 옮기는 것이 비용이 더 많이 든다. 

java에서는 array에 object를 직접 넣는 대신 object는 heap에 있고 이 object를 가리키는 참조 값만 list에 넣어둔다. 그렇기 때문에 그 사이즈는 8byte를 넘지 않고 대부분의 경우 array를 쓰는 것이 성능 면에서 효율적이다.  
 