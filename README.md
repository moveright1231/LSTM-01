# LSTM
한글 시를 data로 입력받아 next 단어를 예측

---

## 프로젝트 개요
- **목표**: 한글 문장을 입력받아 다음 단어를 예측하는 LSTM
  - 순수 NumPy기반으로 LSTM의 게이트 연산과 backpropagtion 구현

 
---

## 주요 특징
- **Custom LSTM 구현** — Forget / Input / Output / Candidate 게이트를 직접 계산  
- **Next-word Prediction** — 입력 단어 시퀀스로 다음 단어를 예측  
- **Softmax + CrossEntropy Loss** 로 학습  
- **Gradient Clipping** 으로 폭주 방지  
- **NumPy Only** — 순수 수식 기반 LSTM 구현  


## 결과

-  Accuracy: 1.0000

