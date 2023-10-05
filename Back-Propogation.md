## 1. vector gradients : 다변수스칼라 함수에 대한 일차 미분

## 2. jacobians(output, input): 다변수벡터 함수에 대한 일차 미분 행렬(전치), "input 벡터 하나"에 대해 output(함수)의 가능한 모든 편미분  
                              : gradient를 일반화, 전체 편미분을 단순히 곱하고 더하는 선형변화 근사

## 3. useful jacobians : 칼럼벡터T칼럼벡터 = 칼럼벡터T                          -> "체인룰"에 이용

## 4. shape convention : 그러나 역전파에서 W(가중치)의 dimension 맞춰줘야 해서   -> "SGD" 쓰려고!!!!!
(linear regression scalar -> (d,1))

## 5. 체인룰 : 합성함수 미분의 곱, 전의 미분 계속 참조해서 분해, 각 차원을 계속 고려해서 맞춰줘야 함
(1) b에 대한 s = u^T * diag(f'(z)) * I = u^Tf'(z)        -> T,(nx1)          = 시그마  // i=j 다르면 0  
(2) W(1,nm)에 대한 -> s미분(cross/soft) * h미분(activation) * z미분(완전계층) =  (시그마)T * xT(1xm) -> "**CONVENTION**" (**nxm**)

# 1. FORWARD
 : 가중치 곱하고 bias 더한거 activation에 전달해서 시그모이드 더하고 업데이트, z는 WTx, **n차원**(n,1^d)
	- 활성화 함수 : "**sigmoid**"  "기울기 소실" 앞단에 기울기 잘 전달이 안돼
				       입력이매우크거나 작으면 가중치 느리게 업데이트, 학습 늦어져서 포화, local minumum, 지수함수 연산복잡	
			               그러나 0~1 확률에 좋고,곡선이라 미묘한 변화감지 유용(logistic 이진)

		       "**ReLU**"      음수면 pass 출력없고 양수에만 그대로 출력, 기울기는 1, 출력값 무한대범위, 연속변수적합(회귀), 기울기손실x
				       과적합 줄임, 계산비용도 줄임
                    **-> 왜 non-linearity? 층 아무리 깊게해도 선형표현이면 하나의 layer로 표현되니까 "층"!!!**

# 2. BACKWARD 오차기반 가중치 업데이트  
: 체인룰을 통해 복잡한 파라미터들과 차원들의 상관관계를 하나하나 고려하여 계산, 이전의 미분값=기울기=영향도, 1로 시작
: softmax,cross ~ acti 까지 동일 시그마로 치환하든 다시 씀 (uTf'(z))	
         -** 최적화 SGD & CROSS ENTROPY(마이너스로그)** : 파라미터는 W 가중치행렬, gradient는 crossentropy
