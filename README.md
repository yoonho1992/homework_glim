### \# ImageProcessor 과제 제출

# 

###### \## 구현 항목

###### 

###### \### 기본 요구사항



\* CLI(Command Line Interface) 기반 24-bit BMP 이미지 처리 프로그램 구현

\* 제공된 `BmpParser`를 활용한 BMP 파일 입출력 지원

\* CLI 옵션 파싱 지원 (`--input`, `--output`, `--filter`)

\* 이미지 처리 결과 BMP 파일 저장

###### 

###### \### 이미지 처리 기능 구현

\* `grayscale`



&#x20; \* RGB 가중치 공식을 이용한 흑백 변환



\* `brightness`



&#x20; \* 픽셀 밝기 조절 (0\~255 범위 클램핑 처리)



\* `threshold`



&#x20; \* 지정된 임계값 기준 흑백 이진화



\* `blur`



&#x20; \* 3×3 Convolution Kernel 기반 Blur 필터



\* `flip-h`



&#x20; \* 좌우 반전(Horizontal Flip)



\### 고급 요구사항



\* 추상 클래스 `FilterBase` 기반 필터 구조 설계

\* 필터 확장이 용이한 OCP(Open-Closed Principle) 구조 적용

\* `--pipeline` 옵션을 통한 필터 체인 처리 지원

\* `--threshold` 옵션 지원

\* 알 수 없는 필터명, 잘못된 Threshold 값 등에 대한 예외 처리 구현



\---



\## 실행 명령어 (예시)



\### Grayscale 변환



```powershell

.\\\\x64\\\\Release\\\\ImageProcessor.exe --input .\\\\Resource\\\\1\\\_astronaut.bmp --output .\\\\Resource\\\\1\\\_astronaut\\\_grayscale.bmp --filter grayscale

```



\### Threshold 처리



```powershell

.\\\\x64\\\\Release\\\\ImageProcessor.exe --input .\\\\Resource\\\\1\\\_astronaut.bmp --output .\\\\Resource\\\\1\\\_astronaut\\\_threshold.bmp --filter threshold:128

```



\### Blur 처리



```powershell

.\\\\x64\\\\Release\\\\ImageProcessor.exe --input .\\\\Resource\\\\2\\\_coffee.bmp --output .\\\\Resource\\\\2\\\_coffee\\\_blur.bmp --filter blur

```



\### Blur 처리 후 Threshold 적용



```powershell

.\\\\x64\\\\Release\\\\ImageProcessor.exe --input .\\\\Resource\\\\2\\\_coffee.bmp --output .\\\\Resource\\\\2\\\_coffee\\\_blur\\\_threshold.bmp --filter blur --threshold 128

```



\### 필터 파이프라인 체인



```powershell

.\\\\x64\\\\Release\\\\ImageProcessor.exe --input .\\\\Resource\\\\3\\\_chelsea\\\_cat.bmp --output .\\\\Resource\\\\3\\\_chelsea\\\_cat\\\_pipeline.bmp --pipeline "grayscale,blur,threshold:128"

```



\### 밝기 조절



```powershell

.\\\\x64\\\\Release\\\\ImageProcessor.exe --input .\\\\Resource\\\\4\\\_text\\\_page.bmp --output .\\\\Resource\\\\4\\\_text\\\_page\\\_bright.bmp --filter brightness:30

```



\### 좌우 반전



```powershell

.\\\\x64\\\\Release\\\\ImageProcessor.exe --input .\\\\Resource\\\\5\\\_checkerboard.bmp --output .\\\\Resource\\\\5\\\_checkerboard\\\_flip.bmp --filter flip-h



각 필터는 `FilterBase`를 상속받아 구현되며, 새로운 필터 추가 시 기존 코드를 수정하지 않고 확장 가능하도록 설계하였습니다.



\---



\## 개발 환경



\* Visual Studio 2022

\* C++17

\* Windows 10 / Windows 11

