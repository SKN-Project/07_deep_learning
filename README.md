# PyTorch 딥러닝과 컴퓨터 비전

PyTorch로 신경망의 학습 루프를 구성하고, 흑백·컬러 이미지 분류부터 전이학습과 객체 탐지까지 다룬 실습입니다.

## 대표 실습

- [오차역전파](01_basic/07_backpropagation.ipynb)에서 순전파, 손실 계산, `loss.backward()`, 옵티마이저 업데이트를 연결합니다.
- [FashionMNIST](02_cnn/02_grayscale_fashion_mnist.ipynb)와 [CIFAR-10](02_cnn/03_color_cifar10.ipynb)에서 입력 채널이 다른 이미지에 CNN 분류기를 적용합니다.
- [ResNet18 전이학습](02_cnn/04_pretrained_cnn_models.ipynb)과 [YOLO 객체 탐지](02_cnn/05_yolo_object_detection.ipynb)에서 사전학습 모델을 활용하고, 분류와 탐지의 출력 차이를 확인합니다.

## 실행

PyTorch가 설치된 Python 커널에서 [오차역전파](01_basic/07_backpropagation.ipynb)부터 실행할 수 있습니다. 이미지 실습은 노트북별 라이브러리, 데이터 및 모델 다운로드 안내를 따릅니다.
