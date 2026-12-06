# [리얼월드 암호학] 손으로 푸는 하이브리드 암호화

> 비대칭 연산으로는 짧은 비밀만 합의하고, 본문은 그 비밀에서 뽑은 대칭 키로 암호화한다.

04의 디피-헬먼, 01의 해시, 03의 XOR 암호를 한 줄로 잇는다. DAY 09에서 본 ECIES의 흐름(임시 키 → 공유 비밀 → 키 파생 → 대칭 암호화)을 손으로 한다.

이 모듈은 10진수(거듭제곱)와 16진수(해시, XOR)를 둘 다 쓴다. 공유 비밀을 해시에 넣을 때만 16진수 두 글자로 바꾼다.

컴퓨터는 쓰지 않는다. 펜과 종이, 그리고 커닝 페이퍼만 있으면 된다. 장난감 크기로 줄였지만 구조는 진짜 알고리즘과 같다. 아래 그림은 실습지를 위에서부터 차례로 자른 것이다. 실습지를 열어 노란 칸을 채우며 따라오면 된다. 정답은 글 맨 아래에 있다.

- **[▶ 브라우저에서 실습지 열기](https://claude.ai/artifact/A9ijRQwEE3mxHHCCVqnQr3)** (빈칸에 입력하면 자동 채점)
- **[▶ Colab에서 검산 노트북 실행](https://colab.research.google.com/github/JimProKing/hybrid_encryption_study/blob/main/practice.ipynb)** (손으로 푼 값을 코드로 확인)
- 깃허브 레포 (인쇄용 `worksheet.html`, 설명서 `guide.md`, 노트북 `practice.ipynb`): https://github.com/JimProKing/hybrid_encryption_study
- 책: 《리얼월드 암호학》 6.2, 6.4절 하이브리드 암호화
- 소요 시간: 약 50분

![하이브리드 암호화 실습지 표제](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/title.png)

## 커닝 페이퍼

계산하는 내내 펴 두는 표다. 실습지 맨 위에 있다.

![커닝 페이퍼: 표기 규칙과 참고표](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/cheatsheet.png)

## Part A. 비대칭 암호만으로는 부족하다

04에서 만든 RSA(n = 33, e = 3, d = 7)로 조금 큰 수를 암호화해 본다.

### 7-1. n보다 큰 메시지를 암호화한다 `[직접 조작]`

![공정 7-1: n보다 큰 메시지를 암호화한다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-1.png)

> **왜:** 실제 RSA-2048도 한 번에 200바이트 남짓만 담는다. 게다가 느리다. 그래서 비대칭 연산으로는 짧은 비밀만 나누고, 본문은 대칭 암호로 암호화한다.

## Part B. 보내는 쪽

수신자 Bob의 공개 키는 B = 19이다 (p = 23, g = 5, 개인 키 b = 15). 보내는 쪽은 Bob의 공개 키만 안다.

### 7-2. 일회용 키 쌍을 만든다 `[직접 조작]`

![공정 7-2: 일회용 키 쌍을 만든다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-2.png)

### 7-3. 공유 비밀을 만든다 `[직접 조작]`

![공정 7-3: 공유 비밀을 만든다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-3.png)

### 7-4. 공유 비밀에서 키 스트림을 뽑는다 `[직접 조작]`

![공정 7-4: 공유 비밀에서 키 스트림을 뽑는다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-4.png)

> **왜:** 공유 비밀을 그대로 키로 쓰지 않고 해시(KDF)를 거친다. 필요한 만큼 키를 뽑을 수 있고, 수학적 구조가 남은 값을 고르게 만든다.

### 7-5. 본문을 암호화해 보낸다 `[직접 조작]`

![공정 7-5: 본문을 암호화해 보낸다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-5.png)

## Part C. 받는 쪽

Bob은 자기 개인 키 b = 15와 받은 R만으로 같은 키를 만든다.

### 7-6. 개인 키로 공유 비밀을 복원한다 `[직접 조작]`

![공정 7-6: 개인 키로 공유 비밀을 복원한다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-6.png)

### 7-7. 복호화한다 `[직접 조작]`

![공정 7-7: 복호화한다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-7.png)

### 7-8. 구조를 정리한다 `[확인 문제]`

![공정 7-8: 구조를 정리한다](https://raw.githubusercontent.com/JimProKing/hybrid_encryption_study/main/img/step_7-8.png)

> **왜:** 이 구조가 ECIES, HPKE다. TLS, PGP, 메신저가 모두 이 방식이다. 실제로는 본문을 XOR이 아니라 AEAD(06 모듈)로 암호화한다.

## 코드로 검산하기 (주피터 노트북)

손으로 푼 값을 Python으로 확인하고, 글자와 키를 바꿔 가며 실험하는 노트북이다. 실습지의 ①~⑥ 단계를 같은 순서로 출력한다. 실행 결과가 저장되어 있어 깃허브에서 그대로 읽을 수도 있다.

- **[▶ Colab에서 바로 실행](https://colab.research.google.com/github/JimProKing/hybrid_encryption_study/blob/main/practice.ipynb)**
- [깃허브에서 보기](https://github.com/JimProKing/hybrid_encryption_study/blob/main/practice.ipynb)

노트북 차례:

- 0. 준비: 장난감 해시와 파라미터
- 1. RSA의 크기 한계 (공정 7-1)
- 2. 봉인과 개봉 (공정 7-2 ~ 7-7)
- 3. 임시 키 재사용과 작은 군의 한계
- 4. 진짜와 비교: X25519 + HKDF + AES-GCM
- 5. 직접 해 보기

## 장난감과 진짜의 차이

| | 이 실습 (장난감) | 실제 | 같은 점 |
|---|---|---|---|
| 키 합의 | DH, p = 23 | X25519, P-256 | 임시 키 쌍으로 수신자 공개 키와 DH |
| 키 파생 | TH8(S, 번호) | HKDF | 공유 비밀을 그대로 쓰지 않는다 |
| 본문 암호화 | XOR | AES-GCM, ChaCha20-Poly1305 | 빠른 대칭 암호가 본문을 맡는다 |
| 표준 | 없음 | ECIES, HPKE (RFC 9180) | (임시 공개 값, 암호문)을 보낸다 |

## 정리

- 비대칭 암호는 느리고 크기 제한이 있다. 대칭 암호는 빠르지만 키를 나눠야 한다. 둘을 합친다.
- 보내는 쪽은 수신자의 공개 키만 있으면 된다.
- 임시 키는 메시지마다 새로 만든다.

> **함정:** 임시 키를 재사용하거나, KDF 없이 DH 출력을 바로 키로 쓰는 것.

---

## 정답

직접 계산한 뒤에 본다. 처음 어긋나는 칸을 찾아 그 칸부터 다시 계산한다.

### 7-1. n보다 큰 메시지를 암호화한다

| 40 mod 33 | 세제곱 | 암호문 (mod 33) | 복호화 결과 |
|:-:|:-:|:-:|:-:|
| **7** | **343** | **13** | **7** |

**보여야 하는 것:** 복호화하면 40이 아니라 `7`이 나온다. n보다 큰 메시지는 담을 수 없다.

### 7-2. 일회용 키 쌍을 만든다

| 임시 비밀 r | 임시 공개 값 R |
|:-:|:-:|
| 4 | **4** |

**보여야 하는 것:** R = `4`. 이 값은 암호문과 함께 보낸다.

### 7-3. 공유 비밀을 만든다

| 19^2 mod 23 | 19^4 mod 23 = S |
|:-:|:-:|
| **16** | **3** |

**보여야 하는 것:** S = `3`

### 7-4. 공유 비밀에서 키 스트림을 뽑는다

*키 1*

| 블록 | 들어온 h | m | ① h⊕m | ② S-box | ③ 섞기 | ④ S-box | ⑤ 섞기 | ⑥ ⊕h = 새 h |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 · 공유 비밀 | 5A | 03 | **59** | **0E** | **EE** | **11** | **10** | **4A** |
| 2 · 번호 01 | **4A** | 01 | **4B** | **98** | **81** | **35** | **56** | **1C** |
| 3 · 길이 | **1C** | 02 | **1E** | **51** | **14** | **59** | **9C** | **80** |

*키 2 (블록 2부터)*

| 블록 | 들어온 h | m | ① h⊕m | ② S-box | ③ 섞기 | ④ S-box | ⑤ 섞기 | ⑥ ⊕h = 새 h |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 2 · 번호 02 | **4A** | 02 | **48** | **93** | **3A** | **BF** | **F4** | **BE** |
| 3 · 길이 | **BE** | 02 | **BC** | **84** | **4C** | **94** | **4D** | **F3** |

**보여야 하는 것:** 키 1 = `80`, 키 2 = `F3`

### 7-5. 본문을 암호화해 보낸다

|  | 블록 1 | 블록 2 |
|:-:|:-:|:-:|
| 평문 | 48 | 49 |
| 키 | **80** | **F3** |
| 암호문 | **C8** | **BA** |

**보여야 하는 것:** 전송: (R = 4, `C8 BA`)

### 7-6. 개인 키로 공유 비밀을 복원한다

*모두 mod 23*

| 4^2 | 4^4 | 4^8 | 4^8 × 4^4 | × 4^2 | × 4 = S |
|:-:|:-:|:-:|:-:|:-:|:-:|
| **16** | **3** | **9** | **4** | **18** | **3** |

**보여야 하는 것:** S = `3`. 보내는 쪽과 같은 값이다.

### 7-7. 복호화한다

|  | 블록 1 | 블록 2 |
|:-:|:-:|:-:|
| 암호문 | C8 | BA |
| 키 | **80** | **F3** |
| 평문 (16진수) | **48** | **49** |
| 글자 | **H** | **I** |

**보여야 하는 것:** `HI`가 돌아온다.

### 7-8. 구조를 정리한다

| 질문 | 답 |
|:-:|:-:|
| 본문을 암호화한 것은 비대칭 키인가 대칭 키인가 | **대칭** |
| r을 재사용해도 되는가? (예/아니오) | **아니오** |

**보여야 하는 것:** 본문은 대칭 키가 암호화했다. r을 재사용하면 키 스트림이 같아져 03의 키 재사용과 같은 일이 벌어진다.

---

- 브라우저 실습지: [실습지 열기](https://claude.ai/artifact/A9ijRQwEE3mxHHCCVqnQr3)
- 검산 노트북: [Colab에서 실행](https://colab.research.google.com/github/JimProKing/hybrid_encryption_study/blob/main/practice.ipynb)
- 실습지, 설명서, 노트북 원본: https://github.com/JimProKing/hybrid_encryption_study
