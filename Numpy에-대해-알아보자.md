# Numpy
`import numpy as np`

기본적으로 numpy를 import할땐 별칭인 np를 사용해 임포트한다.

## Numpy 배열의 기초
### 데이터 타입 이해하기
![13.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/13.png)

파이썬 리스트를 토대로 배열을 만든다.

array에선 모든 타입이 같아야 하며, dtype='타입이름' 을 통해 타입을 지정 해줄 수도 있다.

### 배열 만들기
![14.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/14.png)

```zeros(원소개수, (타입)) //값을 전부 0으로 채움```

```ones(원소개수, (타입)) // 값을 전부 0으로 채움```

```full(원소개수, 지정값, (타입))```

`// n차원으로 원소 지정 생성 가능 튜플형식`

`arrange(시작값, 마지막값, 간격)`

![15.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/15.png)

`linespace(시작값, 마지막값, 개수) // 개수만큼 시작값~마지막값 일정 간격으로 생성한다.`

`random(튜플) //튜플(행렬)로 0~1사이 난수 채워서 생성`

`normal(평균, 표준편차, 튜플) //추가로 평균, 표준편차 설정`

`randint(시작값, 마지막값, 튜플) 시작값 ~마지막-1 값 사이로 채운 행렬 생성`

![16.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/16.png)

`eye(정수값) //정수값 * 정수값의 단위행렬을 생성`

`empty(정수값) // 정수값의 크기를 가지는 초기화되지 않은 배열 만들기. 초기화 되지 않은 메모리값으로 채워져 있음`

### Numpy 표준 데이터 타입
|Data type		|Description|
| ------------------ | -------------------------- |
|bool_		|Boolean (True or False) stored as a byte|
|int_		|Default integer type (same as C long; normally either int64 or int32)|
|intc		|Identical to C int (normally int32 or int64)|
|intp		|Integer used for indexing (same as C ssize_t; normally either int32 or int64)|
|int8		|Byte (-128 to 127)|
|int16		|Integer (-32768 to 32767)|
|int32		|Integer (-2147483648 to 2147483647)|
|int64		|Integer (-9223372036854775808 to 9223372036854775807)|
|uint8		|Unsigned integer (0 to 255)|
|uint16		|Unsigned integer (0 to 65535)|
|uint32		|Unsigned integer (0 to 4294967295)|
|uint64		|Unsigned integer (0 to 18446744073709551615)|
|float_		|Shorthand for float64|
|float16	|Half precision float: sign bit, 5 bits exponent, 10 bits mantissa|
|float32	|Single precision float: sign bit, 8 bits exponent, 23 bits mantissa|
|float64	|Double precision float: sign bit, 11 bits exponent, 52 bits mantissa|
|complex_	|Shorthand for complex128|
|complex64	|Complex number, represented by two 32-bit floats|
|complex128	|Complex number, represented by two 64-bit floats|

## Numpy 배열 조작 & 사용법
Numpy는 배열을 기반으로 만들어졌다.

### 배열 속성 지정
배열의 크기, 모양, 메모리 소비량, 데이터 타입을 결정한다.

![17.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/17.png)

각 배열은 속성으로 `ndim(차원개수), shape(각 차원의 크기), size(전체 배열 크기)`를 가지고 있다.

![18.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/18.png)

이외 유용한 속성으로 배열 데이터 타입인 dtype, 배열 요소 크기를 나타내는 itemsize, 배열 전체크기를 나타내는 nbytes가 있다.

### 배열 인덱싱 : 단일 요소에 접근하기
개별 배열 요소값을 가져오고 설정한다.

![19.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/19.png)

그냥 리스트에 접근하는거처럼 접근 가능하다.

![20.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/20.png)

다차원 배열은 튜플을 써서 배열 항목에 접근한다.

![21.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/21.png)

원소 값이 정해질때는 array 타입을 따른다.

### 배열 슬라이싱 : 하위 배열에 접근하기
큰 배열 내에 있는 작은 하위 배열을 가져오고 설정한다.

![22.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/22.png)

리스트마냥 쓰면된다. `x[start:stop:step]` 형식이다.

![23.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/23.png)

세번째 인자를 음수로하면 역으로 나열 된다. default로 1인걸 확인가능.

![24.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/24.png)

다차원 배열 역시 튜플로 슬라이싱한다.

![25.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/25.png)

슬라이싱 한것을 다른 변수로 받아서 수정하면 본체에도 영향이 간다.

아마 새로운 array 객체로 슬라이싱한것에 대한 정보를 인스턴스에 저장하는데 같은 주소값을 가르키게 설계된것 같다.

만약 같은 주소값을 가르키는 슬라이싱이 싫다면 copy()함수를 이용할 수 있다.

![26.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/26.png)


### 배열 재구조화
해당 배열의 형상을 변경한다.

![27.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/27.png)

reshape(튜플) 을 이용하여 배열의 꼴을 바꿀수 있다. 물론 배열의 사이즈를 맞추어 줘야한다.

np.newaxis는 슬라이싱과 함께 새로운 행 또는 열을 만드는데 사용된다.

`행 : x[np.newaxis, 슬라이싱]`

`렬 : x[슬라이싱, np.newaxis]`

### 배열 결합 및 분할
여러 배열을 하나로 결합하고 하나의 배열을 여러 개로 분할한다.

![28.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/28.png)

기본적으로 최고차 꼴로 결합이 된다. 1차원이면 1차원꼴로 2차원이면 2차원꼴로

default로 axis=0인데 합칠때 1차원으로 합치고 싶으면 n-1, 2차원으로 합치고 싶으면 n-2, n차원으로 합치고싶으면 0 으로 하면 된다.(n은 차원을 의미한다.)

위에 예제에서는 axis=0일때 4 * 3, 1일때 2 * 6 꼴로 된건 확인 할 수 있다.

![29.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/29.png)

또한 vstack, hstack을 사용하여 수직, 수평으로 혼합된 차원의 배열을 합칠수 있다.

결합과 반대로 분할은, np.split, np,hsplit, np.vsplit 함수로 구현된다.

![30.png](https://github.com/ghdic/IT-Study/blob/master/Image/Python/Ipython%26Jupyter/30.png)

`split(arr, [나눌 경계선 좌표])`

`vsplit(arr, [수평으로 나눌 경계선 좌표])`

`hsplit(arr, [수직으로 나눌 경계선 좌표])`

