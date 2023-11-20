# 1. GLOVE (global vectors for word representation)
- 임베딩된 두 벡터의 내적 = 동시발생확률의 비율 (context given center) 되도록 loss 최소화!
- "동시발생?" : window based co-occurence(행렬) & word document matrix(빈도수, 통계기반)

- direct prediction - corpus size가 커지면 오래걸리고, 통계 사용불가(전체x, window), 비교분석에서 좋음
- count based       -  빠르고 효율적 통계정보, 유사도 파악, 큰 빈도수 불필요한 중요도 부여(불균형, 비교분석x)

## <조건> 
(1) center와 context는 언제든 바뀔 수 있음 
(2) "동시등장행렬은 symmetric이니까" F 함수 역시 항등원 따라야함

## <과정>

- "2개의 임베딩 벡터" & "1개의 context vector" 

	1. (세개의 벡터들의 관계)         = 동시발생확률 비율, VECTORS = "SCALAR"
	(2. (중심벡터 관계(뺄셈), 주변) = 동시발생확률 비율)
	3. (중심벡터 관계(뺄셈)T주변)   = 동시발생확률 비율, SCALAR

	4. 항등원(input 실수영역 + -> output 0~1사이 x) 이용 => 내적 / 내적
	5. F가 exp <- 항등원 만족시킴(+->x)  => exp(내적/내적)
	6. 분자 log(학습돼야함)  -> logX_ik(관측값) "-" log X+i(i행더한값)("상수항" 치환, k랑 i 바꿔도 호환돼야하고, k에 independent) => "BIAS" 로 만들어줌
	7. 목적함수(least-squared) = sum(학습돼야하는 embedding,param + bias - 관측값)^2 를 최소화!!
	8. 목적함수 x f(X_ik) : f(0)=0(log 무한대), max값 설정해서 overweigted 막고, 너무 작게 나오는건 non-decreasing 
	9. max(=1) 넘기면 1, 아니면 hyperparameter 조정(3/4)
	10. svd 차원축소 통해 w, w~ w조정
***

# 2. 평가
(1) 내부평가 : subtask, 워드임베딩 자체 성능, 빠르다,  real task와 상관관계가 정해지지 않아서 실제 도움되는지 모름
	- word analogies : 구문적 유추(man:woman::king:?), 의미론적 유추(서울,다른도시들)
	- correlation evaluation : 벡터간 거리와 상관관계에 대한 인간의 평가를 비교

(2) 외부평가 : real task(현실에서 워드벡터 사용), 느림, 모델 문제인지 시스템 문제인지 임베딩 문제인지 파악이 안됨     
	- 개체명인식기(Named Entity Recognition) : 지명,기관명 등 이진분류, logistic classifier

***
# 3. 다의어(흔히일반, 오래전부터)와 모호성
(1) window 내 occurrence 정보 -> 가중평균으로 context 가중평균으로 표현 -> spherical kmeans kluster 
     ->  하나의 단어가 벡터공간에서 서로 다른 클러스터 형성하면, 단어를 여러개로 분류해서 벡터를 생성(다시 레이블링, representation 학습)

(2) 한 단어가 서로 다른 벡터들로 나누어지는데, 이를 가중치(얘 빈도/전체빈도) 부여해서 선형결합함, 즉 새로운 워드벡터 생성 -> 클러스터링 학습