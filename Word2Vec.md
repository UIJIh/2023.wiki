[📹Reference : 고려대학교 강필성 교수님](https://www.youtube.com/watch?v=s2KePv-OxZM&list=PLetSlH8YjIfVzHuSXtG4jAC2zbEAErXWm&index=8)
(+ cs224n)

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/1a746a27-d9b1-4100-92c7-baf08d9c5c3f">


# Gradient가 흘러가는 방식
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/3b8c29df-51e0-40ed-8670-7b18035b098a">

# Skip-gram
- no activation fun
- neural network이지만 "Linear Struture"

<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a3cb5d3e-2043-4eab-bfd3-3017e7bf42ec">
<br>
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/a2c5cc07-0231-4f86-8786-ef9bfae77f63">
<br>
<img width="1000" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/03600d2a-29a2-4c4b-a483-d66fe95c6394">

"원핫인코딩" -> 차원축소 필요
-> "시소러스" (상의어/유의어) -> 사전구축 시간,신조어,뉘앙스,유사도계산 불가(원핫벡터라 내적0 = orthogonal = 독립 = cos90)

## 1. 원핫벡터!!!!
-단어를 벡터로 가장 간단
- 그러나 희소행렬 0or1, discrete, 유사도x, 차원문제

## 2. 밀집벡터!! 분포가설 -> 분산표현 (window로 차원문제 극복)
<분포가설 : 동일 맥락, 즉 주변 단어들은 의미가 유사할 것이다.>
<분산표현 : 단어의 의미를 정확하게 파악할 수 있는 벡터표현(고정길이 內), 워드임베딩
              : 저차원에 단어의 의미를 여러차원에 분산하여 연속한 실수로 표현>

그래서 워드벡터들은? 유사도!!!!(벡터내적) "워드 임베딩(포함하다), 워드 representation"
- 각 단어에 대해 밀집벡터를 만듦. 유사한 맥락에서 등장하는 단어들의 벡터(주변단어)와 유사하게 선택될것
- 그니까, 단어의 유사도 반영해서 단어의 의미를 벡터화

## <FRAMEWORK>
### 1. word2vec

- "추론" -> 반복해서 출현패턴 학습
- 중심단어와 주변단어

	1. corpus

	2. 모든 단어는 벡터로 표현

	3. 위치 t에서 center word c, context word o

	4. c&o 유사도를 이용해서 확률 계산

	5. 확률을 최대화(MLE)하기 위해 word vectors(W) 계속 조정


(activation function x)

### (1) Continuous Bag of Words

- 주변 -> 중심
- window size가 n일때, 주변단어 수는 중심단어 기준 2n개
- sliding window
- projection layer = (input * 가중치 matrix(lookup table)) -> 평균

	1. "INPUT LAYER" "2m(v)차원" : 2n개의 context word를 input (1 x 2m(v))

	2. weight matrix(params) : W(2m(v) x n) -> 각 단어에 대응하는 W의 row가 결과(embedded)(분산표현)

	3. "PROJECTION LAYER" "n차원" : 2m개의 평균

	4. W' : score 계산

	5. "OUTPUT LAYER" "SOFTMAX" "2m(v)차원"



### (2) Skip-gram

- 중심(v-dim) -> 주변(2n*v)
- objective function - maximize log probability
- word vectors는 R^d(사용자정의)

	1. "INPUT LAYER" "2m(v)차원" : 1개의 center word를 input (1 x 2m(v))

	2. weight matrix(params) : W(2m(v) x n) -> 각 단어에 대응하는 W의 row가 결과(embedded)(분산표현)

	3. "LINEAR NEURONS" "n차원" 

	4. W'(n x v) -> 각 column이 context word에 대한 정보 (내적)

	5. "OUTPUT LAYER" "SOFTMAX" "2m(v)차원"

- GRADIENT ASCENT : max_log -> 미분해서 gradient -> (이미 관찰된 context vector - current word에 대한 expexted context word 값)
                              : W(t+1) = W(t) + a(gradient) -> 즉, 가중치행렬, 다시말해 최적 "임베딩벡터" 찾는 것

### (3) SGD "확률적 경사 하강법"

- 모든 window, 즉 corpus 전체 고려하기때문에 gradient 계산 너무 오래 걸림
- 랜덤으로 한개의 sample data(배치크기1)를 뽑아 gradient 계산 -> "빠름"
- 한개의 data라 요동심해서 local minimum 쉽게 빠져나옴, 여전히 global 최소값 도달 힘듦 -> mini-batch(일부데이터)