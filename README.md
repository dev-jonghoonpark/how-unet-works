# How U-Net Works

**깊은 층은 “무엇”을, 얕은 층은 “어디”를 안다.** 「U-Net: Convolutional Networks for Biomedical Image Segmentation」(Ronneberger, Fischer & Brox, MICCAI 2015)을 브라우저에서 직접 실험하며 배우는 인터랙티브 교육 자료입니다. U-Net은 이미지를 줄여 가며 넓게 본 깊은 특징을 다시 키우면서, 줄이기 전에 남겨 둔 얕은 특징을 **같은 단계끼리 채널 방향으로 이어 붙입니다**(스킵 연결).

🔗 **[데모 바로가기](https://dev-jonghoonpark.github.io/how-unet-works/)**

## 다루는 내용

1. **픽셀마다 답해야 하는 문제** · 맥락과 위치, 슬라이딩 윈도의 두 가지 약점, FCN
2. **줄이면 무엇을 잃나** · 칸마다 답이 하나일 때 풀링 횟수에 따른 IoU
3. **구조** · 572 → 388 크기 추적기(패딩 없음/패딩 1), 입력 크기 공식 16m + 60, 23층과 파라미터 31,030,658개, 단계별 수용 영역
4. **왜 더하지 않고 이어 붙이나** · 손계산, ResNet·FCN과 비교
5. **직접 학습** · U-Net, 스킵 없는 모델, 풀링 없는 모델을 브라우저에서 동시에 학습하고 경계 오류와 안쪽 오류 비교
6. **패딩 없는 합성곱과 겹쳐 자르기** · 타일 크기에 따른 타일 수와 계산량
7. **손실** · 픽셀별 교차 엔트로피(식 1), 붙은 세포를 떼어 놓는 가중치 지도(식 2)
8. **탄성 변형** · 3×3 격자의 이동량으로 이미지와 정답을 함께 휘기
9. **학습 설정과 결과** · 배치 1과 모멘텀 0.99, ISBI 결과(모든 지표에서 1위는 아님)
10. **PyTorch 코드** · 파라미터 수와 출력 크기를 확인한 구현
11. **U-Net은 왜 확산 모델에 쓰였나** · 원 논문, DDPM, Stable Diffusion v1 비교, DiT
12. **정리** · 13. **퀴즈** 8문항

## 참고

- Ronneberger, Fischer & Brox (2015), *U-Net: Convolutional Networks for Biomedical Image Segmentation*, MICCAI 2015 — [arXiv:1505.04597](https://arxiv.org/abs/1505.04597) · [저자 페이지](https://lmb.informatik.uni-freiburg.de/people/ronneber/u-net/)
- Long, Shelhamer & Darrell (2014), *Fully Convolutional Networks for Semantic Segmentation* — [arXiv:1411.4038](https://arxiv.org/abs/1411.4038)
- Ho, Jain & Abbeel (2020), *Denoising Diffusion Probabilistic Models* — [arXiv:2006.11239](https://arxiv.org/abs/2006.11239)

데모의 그림은 모두 합성한 것이며 실제 현미경 사진이나 논문의 학습된 가중치를 쓰지 않습니다. 데모 3은 논문의 U-Net을 축소한 신경망을 실제로 학습시키고, 나머지 데모는 식을 그대로 계산합니다. 외부 의존성 없이 `index.html` 하나로 동작합니다.

함께 보기: [How ResNet Works](https://dev-jonghoonpark.github.io/how-resnet-work/) · [How Dilated Convolution Works](https://dev-jonghoonpark.github.io/how-dilated-conv-works/) · [How DDPM Works](https://dev-jonghoonpark.github.io/how-ddpm-works/) · [How Stable Diffusion Works](https://dev-jonghoonpark.github.io/how-stable-diffusion-works/)

[how-ai-works](https://github.com/dev-jonghoonpark/how-ai-works) 시리즈의 일부입니다.
