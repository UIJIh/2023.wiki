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

<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/413ecb49-ced1-46e7-b59d-25e37a6dbe3a"><br>

# ones(), zero() / ones_like() : **같은 shape & dtype**
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/85cca80b-0fa8-4864-81b7-3f8a5cd45df1"><br>

<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/5e3f5252-a783-4fa0-9e1d-21b92f52e589"><br>


# 2d array
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/2252e936-c4c4-4a76-9891-9fcb34df2fad"><br>

# rand(), rand_like()

### [format 포맷팅](https://planharry.tistory.com/11)
- 포맷 코드 사용 (%d, %s 등)
- 포맷 함수 사용 ( { } .format )

<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/58031f59-5e9f-40e6-9809-30b81646a3bd"><br>

# dtype
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/2ec47162-4650-488a-87ee-9c2cacb53b94"><br>

# Matrix Multiplication - 3 ways
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/e75bfa6f-7682-4d4e-94f8-a65837b2fb32"><br>

## matmul vs mul
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/77d1cb77-a1ea-477d-b808-108e5e465a43"><br>

# GPU
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/6aede4b5-cb80-4151-8d12-5cafdb1b4fab"><br>

# DataLoader?
- DataLoader(데이터셋, 미니배치 크기(보통2^n), shuffle)
- 더 나은 readability와 modularity을 위해 데이터셋 코드를 모델 학습 코드로부터 분리
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/bdaa2382-f638-4dee-99a1-a256a714ef22"><br>
[참고](https://yeong-jin-data-blog.tistory.com/entry/%ED%8C%8C%EC%9D%B4%ED%86%A0%EC%B9%98-%EC%8A%A4%ED%84%B0%EB%94%94-DataLoader-%EC%82%AC%EC%9A%A9)

## Dataset (torch.utils.data.Dataset)
- init(self): 여기서 필요한 변수들을 선언한다. init 함수는 Dataset 객체가 생성될 때 한 번만 실행됩니다.
- get_item(self, index): 만든 리스트의 index 에 해당하는 샘플을 데이터셋에서 불러오고 전처리를 실행한 다음 tensor 자료형으로 바꾸어 리턴하는 구조이다.
- len(self): 학습 데이터의 갯수를 리턴한다.

```Python
class CustomDataset(Dataset):
    def __init__(self):
    # 생성자, 데이터를 전처리 하는 부분   

    def __len__(self):
    # 데이터셋의 총 길이를 반환하는 부분   

    def __getitem__(self,idx):
    # idx(인덱스)에 해당하는 입출력 데이터를 반환한다.
```
## DataLoader (torch.utils.data.DataLoader)
- **Dataset을 batch기반의 딥러닝모델 학습을 위해서 미니배치 형태로 만들어서 우리가 실제로 학습할 때 이용할 수 있게 형태를 만들어주는 기능**

```python
DataLoader(dataset, batch_size=1, shuffle=False, sampler=None,
           batch_sampler=None, num_workers=0, collate_fn=None,
           pin_memory=False, drop_last=False, timeout=0,
           worker_init_fn=None)
```
[참고](https://wikidocs.net/156998)

## datasets args
- root(string) : root directory data set
- train(bool, optional) : create dataset
- download(bool, optional) : from the internet
- transform(callable, optional) : a function, ToTensor()
- target_tranform(callable, optional) : a function -> 데이터셋의 각 타겟(레이블)에 대해, one_hot_encode

```
데이터셋의 레이블 또는 타겟은 일반적으로 해당 데이터가 어떤 클래스 또는 범주에 속하는지를 나타내는 값입니다. 
기계 학습의 분류 문제에서 각 데이터 포인트에는 해당 데이터가 속하는 클래스를 나타내는 레이블이 포함되어 있습니다.

예를 들어, 손글씨 숫자(MNIST 데이터셋의 경우)를 분류하는 작업을 수행한다고 가정해 봅시다. 
각 이미지에는 0부터 9까지의 숫자 중 하나에 해당하는 레이블이 있습니다. 이 레이블은 해당 이미지가 어떤 숫자를 나타내는지를 지정합니다. 
이 레이블 또는 타겟은 모델이 학습할 때 사용되는 실제 정답값이 되는 것입니다.

따라서, 데이터셋의 레이블 또는 타겟은 모델이 학습하는 동안 예측하려는 대상 값이며, 모델은 입력 데이터와 이 레이블 간의 관계를 학습하려고 노력합니다.
```

<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/94e03e87-e128-47e8-aae1-ae2db23ba2e2"><br>

<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/f30bc41a-533c-4fbf-bd6d-c189812ee3dc">

<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/ed1ac3ff-b4d2-4d64-b4fd-58a730bc2263">


```
`train dataset: (60000, 2, 1, 29, 29)`이라는 표현은 다차원 배열 또는 텐서의 크기(shape)를 나타냅니다. 
여기서 각 숫자는 해당 차원의 크기를 나타냅니다. 

- **60000:** 이 텐서는 60,000개의 데이터 포인트를 가지고 있습니다. 일반적으로 이는 학습 데이터셋의 크기를 나타냅니다.

- **2:** 각 데이터 포인트는 2개의 채널을 가지고 있습니다. 이것은 흑백 이미지의 경우 픽셀 값이 하나인 경우일 수 있고, 컬러 이미지의 경우 Red, Green, Blue(RGB) 세 개의 채널을 나타낼 수 있습니다.

- **1:** 각 채널은 1개의 픽셀을 가지고 있습니다. 이것은 주로 이미지의 깊이(높이)를 나타냅니다.

- **29:** 이미지의 높이(또는 행)는 29입니다.

- **29:** 이미지의 너비(또는 열)도 29입니다.

따라서 이 텐서는 60,000개의 데이터 포인트로 구성되며, 각각의 데이터 포인트는 2개의 채널을 가지며, 
각 채널은 1개의 픽셀을 가지고 있고, 픽셀은 29x29 이미지를 나타냅니다. 
이러한 형태는 주로 컨볼루션 신경망(Convolutional Neural Network, CNN)과 같은 이미지 처리에 사용되는 데이터 형식입니다.
```

# torch.nn.Module : pytorch에서 각각 레이어/모델을 구성할 때, nn.Module을 [상속](https://scored-a-belter.tistory.com/7)

ppt + pdf
https://daebaq27.tistory.com/60
https://wikidocs.net/194943

# nn.Sequential()

https://dororongju.tistory.com/147

```
import torch.nn as nn

class MyModel(nn.Module):
    def __init__(self):
        super(MyModel, self).__init__()
        self.layer1 = nn.Linear(6, 10)
        self.relu1 = nn.ReLU()
        self.layer2 = nn.Linear(10, 5)
        self.relu2 = nn.ReLU()
        self.layer3 = nn.Linear(5, 4)
        self.relu3 = nn.ReLU()
        self.layer4 = nn.Linear(4, 3)
        self.relu4 = nn.ReLU()
        self.layer5 = nn.Linear(3, 1)

    def forward(self, x):
        x = self.layer1(x)
        x = self.relu1(x)
        x = self.layer2(x)
        x = self.relu2(x)
        x = self.layer3(x)
        x = self.relu3(x)
        x = self.layer4(x)
        x = self.relu4(x)
        x = self.layer5(x)
        return x

model = MyModel()
```

# optimizer

```python
optimizer = torch.optim.SGD(model.parameters(), lr=learning_rate)
```

## step(), lr
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/0cda473a-201f-455a-a53c-2f027601d9b9"><br>

# train
<img width="600" alt="image" src="https://github.com/UIJIh/2023/assets/116754983/716c4ab6-676b-4f42-98d8-6f5b343a2c3c"><br>
https://www.daleseo.com/python-enumerate/

# test
- with **torch.no_grad()** :  [이유](https://tutorials.pytorch.kr/beginner/basics/autogradqs_tutorial.html)

```
1. **함수 시그니처:**
   ```python
   def test(dataloader, model, loss_fn):
   ```
   - `test` 함수는 세 개의 인자를 받습니다: `dataloader`는 테스트 데이터를 로드하는 데 사용되는 데이터로더, `model`은 평가할 모델, `loss_fn`은 손실 함수입니다.

2. **테스트 전환 및 변수 초기화:**
   ```python
   size = len(dataloader.dataset)
   num_batches = len(dataloader)
   model.eval()
   test_loss, correct = 0, 0
   ```
   - `size`는 전체 테스트 데이터셋의 크기를 나타냅니다.
   - `num_batches`는 데이터로더의 배치 수를 나타냅니다.
   - `model.eval()`은 모델을 평가 모드로 전환합니다. 이는 드롭아웃(dropout) 및 배치 정규화(batch normalization)와 같은 학습 중에만 사용되는 기능들을 비활성화합니다.
   - `test_loss`와 `correct`는 테스트 손실과 정확도를 계산하기 위한 변수입니다.

3. **테스트 루프:**
   ```python
   with torch.no_grad():
       for X, y in dataloader:
           X, y = X.to(device), y.to(device)
           pred = model(X)
           test_loss += loss_fn(pred, y).item()
           correct += (pred.argmax(1) == y).type(torch.float).sum().item()
   ```
   - `torch.no_grad()`는 테스트 중에는 경사(gradient)를 계산하지 않도록 합니다. 이는 테스트 단계에서는 모델의 매개변수를 업데이트하지 않기 위함입니다.
   - `for X, y in dataloader:`는 각 배치에 대해 반복합니다. `X`는 입력 데이터, `y`는 해당 레이블을 나타냅니다.
   - `X`와 `y`를 GPU로 옮기고, 모델에 입력 데이터를 전달하여 예측값 `pred`를 얻습니다.
   - `loss_fn`을 사용하여 예측값과 실제 레이블 간의 손실을 계산하고, 이를 `test_loss`에 더합니다.
   - `pred.argmax(1) == y`는 각 데이터 포인트에 대해 예측한 클래스가 실제 클래스와 일치하는지 여부를 나타내는 불리언 마스크를 생성합니다. `type(torch.float)`로 변환하여 맞은 경우는 1, 틀린 경우는 0으로 변환하고, 이를 합산하여 전체 맞은 개수를 계산하여 `correct`에 더합니다.

4. **평가 및 출력:**
   ```python
   test_loss /= num_batches
   correct /= size
   print(f"Test Error: \n Accuracy: {(100*correct):>0.1f}%, Avg loss: {test_loss:>8f} \n")
   ```
   - 평균 손실과 정확도를 전체 배치 및 데이터셋 크기로 나누어 계산합니다.
   - 최종적으로 정확도와 평균 손실을 출력합니다.

이 함수를 사용하면 주어진 모델과 데이터셋에 대한 테스트 정확도와 손실을 간편하게 평가할 수 있습니다.
```
