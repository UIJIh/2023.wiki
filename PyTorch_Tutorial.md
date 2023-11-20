# PyTorch?
- 페이스북 공개 : Lua 언어로 개발된 Torch를 파이썬으로 개발 (2017)
- 초기 : NumPy 라이브러리처럼 연산을 위한 라이브러리로 공개
- GPU를 이용한 **tensor 조작 및 동적 신경망 구축**이 가능하도록 딥러닝 프레임워크로 발전시킴
- 유연하고 빠른 속도

# 구성요소
- **torch** : main namespace, 텐서 등 다양한 수학 함수
- **torch.autograd** : 자동 미분 라이브러리
- **torch.nn** : 신경망 구축을 위한 데이터 구조나 레이어 등의 라이브러리
- **torch.multiprocessing** : 병럴 처리 라이브러리
- **torch.optim** : SGD를 중심으로 한 파라미터 최적화 알고리즘 제공
- **torch.utils** : 데이터 조작 등 유틸리티 기능 제공

# Tensor?
- **데이터를 담는 container(기본 구조)**
- 일반적으로 수치형 데이터
- NumPy의 ndarray와 유사 (n차원 array)
- GPU 사용, 빠른 연산

<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/413ecb49-ced1-46e7-b59d-25e37a6dbe3a"><br>

# ones(), zero() / ones_like() : **같은 shape & dtype**
<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/85cca80b-0fa8-4864-81b7-3f8a5cd45df1"><br>

<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/5e3f5252-a783-4fa0-9e1d-21b92f52e589"><br>


# 2d array
<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/2252e936-c4c4-4a76-9891-9fcb34df2fad"><br>

# rand(), rand_like()

### [format 포맷팅](https://planharry.tistory.com/11)
- 포맷 코드 사용 (%d, %s 등)
- 포맷 함수 사용 ( { } .format )

<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/58031f59-5e9f-40e6-9809-30b81646a3bd"><br>

# dtype
<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/2ec47162-4650-488a-87ee-9c2cacb53b94"><br>

# Matrix Multiplication - 3 ways
<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/e75bfa6f-7682-4d4e-94f8-a65837b2fb32"><br>

## matmul vs mul
<img width="550" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/77d1cb77-a1ea-477d-b808-108e5e465a43">




