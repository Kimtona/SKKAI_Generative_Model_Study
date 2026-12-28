<p align="center">
  <img src="assets/banner.png" alt="고양이 사진에 노이즈가 점차 더해지는 diffusion forward process" width="100%">
</p>

# SKKAI 생성 모델 스터디

성균관대학교 인공지능 학회 **SKKAI**의 생성 모델(Generative Models) 스터디 기록 저장소입니다.

## 스터디 개요

- **일시:** 2027년 1/23 ~ 2/27 매주 토요일 (시간 미정)
- **기간:** 6주
- **주차별 학습량:** 강의 3편 (4주차는 2편)
- **주요 주제:** Autoregressive Model, VAE, Normalizing Flow, GAN, Energy-Based Model, Diffusion Model, Flow Matching
- **진행 방식:** 매회 강의를 나누어 공부하고, 발표와 토론 내용을 기록합니다.
- **온라인 참여:** 온라인 참여자는 원활한 소통을 위해 카메라를 켜는 것을 원칙으로 합니다.

강의 학습은 KAIST 성민혁 교수님의 **AIC313/CS378: Introduction to Generative Models (Fall 2026)** 를 중심으로 진행합니다.

- **강의 계획:** https://generative-models.kaist.ac.kr/
- **강의 영상:** [YouTube 재생목록](https://www.youtube.com/watch?v=ebekKZD6mEk&list=PLBLrf00AoWag)
- **교재:** Kevin P. Murphy, [Probabilistic Machine Learning: Advanced Topics](https://probml.github.io/pml-book/book2.html)

## 참가 인원

| 소속세션 | 이름 | 대학 | 전공 | 기수 | 직책 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| Multimodal AI | 김정연 | 성균관대학교 | 인공지능융합전공 | 2기 | 세션장 |
| SKKAI ZERO | 정진웅 | 고려대학교 | 컴퓨터학과 | 2기 | 멘토 |
| SKKAI ZERO | 이도향 | 성균관대학교 | 통계학과 | 4기 | 세션원 |
| On-Device AI | 장우혁 | 성균관대학교 | 인공지능융합전공 | 2기 | 세션장 |
| AI4Science | 박상혁 | 성균관대학교 | 신소재공학부(전기전자공학부, 기계공학부) | 4기 | 세션원 |
| Medical AI | 이채현 | 성균관대학교 | 시스템경영공학과 | 4기 | 세션원 |
| Physical AI - Robotics | 이윤지 | 성균관대학교 | 경영학과(소프트웨어학과) | 3기 | 세션장 |
| - | 김하종 | 성균관대학교 | 소프트웨어학과 | 1기 | 학회장 |
| Physical AI - Robotics | 황준민 | 성균관대학교 | 기계공학과 | 3기 | 부학회장 |

## 주차별 발표자

강의 제목과 번호는 유튜브 재생목록을 따르며, 제목을 누르면 강의 영상으로 이동합니다. 재생목록에 없는 11강과 15강은 제외했습니다.

<table align="center">
  <thead align="center">
    <tr align="center">
      <th align="center">주차</th>
      <th align="center">강의</th>
      <th align="center">lecture</th>
      <th align="center">자료 링크</th>
      <th align="center">발표자</th>
      <th align="center">리뷰 업로드</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center" rowspan="3">1주차<br>(1/23)</td>
      <td align="center"><a href="https://www.youtube.com/watch?v=ebekKZD6mEk">Probability Background</a></td>
      <td align="center">lec_2</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRRENQanpxbzlweVJybWhJVk4yMlN3NEFTWnBqLXNHcE1hNkZxWExkZFNUZmpjP2U9UGw1dzdX&amp;cid=60562023B6640282&amp;id=60562023B6640282%21sea3c3ec2daa34672b9a1215376d92c38&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
      <td align="center" rowspan="3"><a href="lecture/01/">lecture/01/</a></td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=9FvcuX99HOs">Autoregressive Models</a></td>
      <td align="center">lec_3</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQkJnSWNiYUNuUlQ1OWVyeWpQRV9xVEFZaEJBTlRRcDlrMDc1ckZwTjE2ZFlNP2U9WlpnVGhw&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s1b87804129684fd19f5eaf28cf13fa93&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=A3pCYCQuJEM">Variational Autoencoders 1</a></td>
      <td align="center">lec_4</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQ2V0OFZXSm4xaFFaRExLMWpDVk9FOUFYaHBPb0puY3pIOTg5eHdRZ1BZeTVRP2U9T2VQVGVk&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s56c5b79e7d26416190cb2b58c254e13d&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center" rowspan="3">2주차<br>(1/30)</td>
      <td align="center"><a href="https://www.youtube.com/watch?v=tH7cP0zGIH4">Variational Autoencoders 2</a></td>
      <td align="center">lec_5</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQVY5NDRoNXBMUFNaZEQ3bW83cDZwR0FkZVBXdHNCV3lNVFVDUEFEWlgwY2VVP2U9UFljT3d3&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s218ef71592e649cf9743ee6a3ba7aa46&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
      <td align="center" rowspan="3"><a href="lecture/02/">lecture/02/</a></td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=CM-Mz2P73y8">Normalizing Flows 1</a></td>
      <td align="center">lec_6</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQVFYV3VKWURfOVM0QUdpQWdQcjJnOEFZZzNLY1BSd0NuY0dFd2pCNTM0SXB3P2U9NmtseFpp&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s896b5d103f604bfd800688080faf683c&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=qaek_SbJ9Q8">Normalizing Flows 2</a></td>
      <td align="center">lec_7</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQ2FWQWVmZGFJOFE2T1NIUGNqQ2h2MEFidW44c3REOUlyV2JKNmhFaXp4WlRzP2U9Q3JHNzc0&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s9f07549aa275433ca3921cf7230a1bf4&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center" rowspan="3">3주차<br>(2/6)</td>
      <td align="center"><a href="https://www.youtube.com/watch?v=e-jYlnBRXI0">Generative Adversarial Networks</a></td>
      <td align="center">lec_8</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQ1d5M3lSRVktcVNxeUU4UE5zdVc4NEFXV2NkMjFzbkdaeDZKQTMwRlNPRlNvP2U9ZjNTM1lW&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s917ccb968f114aaaac84f0f36cb96f38&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
      <td align="center" rowspan="3"><a href="lecture/03/">lecture/03/</a></td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=8utrlNb_L4M">Energy-Based Models 1</a></td>
      <td align="center">lec_9</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQUN6SFhrU3RMbFFhY0FoNmZiSjJyeEFRa3BLMjhVOFBpb2FWRkxubUxVV1I4P2U9TFNCcW1a&amp;cid=60562023B6640282&amp;id=60562023B6640282%21se475cc02d24a41e5a70087a7db276af1&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=uqf1W2eYba8">Energy-Based Models 2</a></td>
      <td align="center">lec_10</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRREt5UVdNMWtJRVNMeTlWaXFub2xsSkFUX1psd3dzU3dvSFNwUkp5bExERFJRP2U9M1dqM3E2&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s8c05c9ca42d64804bcbd562aa7a25949&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center" rowspan="2">4주차<br>(2/13)</td>
      <td align="center"><a href="https://www.youtube.com/watch?v=5zN9cSBeqYc">Denoising Diffusion Probabilistic Models 1</a></td>
      <td align="center">lec_12</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQUw4TnkxZDctYVFvUTktQW81SGd4VkFmdDcwZmFPUGFGRTdKUzUwLUxtekp3P2U9c0VlWHFJ&amp;cid=60562023B6640282&amp;id=60562023B6640282%21sb5dcf00bbf77429a843df80a391e0c55&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
      <td align="center" rowspan="2"><a href="lecture/04/">lecture/04/</a></td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=KbcGfOZuhtw">Denoising Diffusion Probabilistic Models 2</a></td>
      <td align="center">lec_13</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRRDFIUDJ1YVpCX1JwektMUVhrZnZpdkFTLUgxbnJ5NklCbmdEZk1JVl9IM2RjP2U9djB5UGJ4&amp;cid=60562023B6640282&amp;id=60562023B6640282%21saefd1cf59069467f9cca2d05e47ef8af&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center" rowspan="3">5주차<br>(2/20)</td>
      <td align="center"><a href="https://www.youtube.com/watch?v=NHqolGqioao">Score Matching and Diffusion Models</a></td>
      <td align="center">lec_14</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQWMzbHgzcjhIa1JMVGx3UW5SM01mZ0FmMTgtazRzV2pZUi1Xb0JnXy1PenhZP2U9dWJNU2dk&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s775cde1cc1af44e4b4e5c109d1dcc7e0&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
      <td align="center" rowspan="3"><a href="lecture/05/">lecture/05/</a></td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=ETeI5Hj3wjE">Conditional Generation / Latent Diffusion</a></td>
      <td align="center">lec_16</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRRG5IZlV1SXBYdlJiVGdhekxLZE8wd0FadVhkS3BCNXFlQjVRVE5CbVJyQ0FBP2U9dVQ2djRU&amp;cid=60562023B6640282&amp;id=60562023B6640282%21s2ef51de7952245efb4e06b32ca74ed30&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=G5ICvOwUUC4">VDMs / Diffusion in Continuous Time</a></td>
      <td align="center">lec_17</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQW5oeHp1bEwxRlRxeUtLbnk5WTdvQ0FjRmhldEw2SVYzUE1RY1hCTUwybUhjP2U9Y3F4TmFC&amp;cid=60562023B6640282&amp;id=60562023B6640282%21see1c8727bd944e45ac8a2a7cbd63ba02&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center" rowspan="3">6주차<br>(2/27)</td>
      <td align="center"><a href="https://www.youtube.com/watch?v=hQVuY7Tp55w">Flow Matching</a></td>
      <td align="center">lec_18</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRREE3dzdSM3JCblQ3MGppdzZPZzd6a0FSeGxybzB1bi1YR0Y0WnJ2YXRXVlhjP2U9dXBYMXBj&amp;cid=60562023B6640282&amp;id=60562023B6640282%21sd10eefc0b0de4f67bd238b0e8e83bce4&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
      <td align="center" rowspan="3"><a href="lecture/06/">lecture/06/</a></td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=H4htFfe5-CI">Diffusion and Flow Models – Summary</a></td>
      <td align="center">lec_19</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRQk5nVTZ3TktKVVFZM0s5NU1ZTkJmdEFmbU1rRlNVZXlaZUJ0Q1QyV1JMM1FvP2U9RlplSG9N&amp;cid=60562023B6640282&amp;id=60562023B6640282%21sb04e814da23441548dcaf793183417ed&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
    <tr>
      <td align="center"><a href="https://www.youtube.com/watch?v=QSlm1wOo0nY">Advanced Topics &amp; Course Wrap-Up</a></td>
      <td align="center">lec_20</td>
      <td align="center"><a href="https://onedrive.live.com/?redeem=aHR0cHM6Ly8xZHJ2Lm1zL2IvYy82MDU2MjAyM2I2NjQwMjgyL0lRRER4aV9ZSUxwWVRiWGU2YnV3RGx6TEFYdExxa0dka0lTdUpWQjlCeEN6UzZJP2U9ekpNbkxn&amp;cid=60562023B6640282&amp;id=60562023B6640282%21sd82fc6c3ba204d58b5dee9bbb00e5ccb&amp;parId=60562023B6640282%21s6facf5ce255248ab8e3a6a4eb357ee90&amp;o=OneUp">Slides</a></td>
      <td align="center">미정</td>
    </tr>
  </tbody>
</table>

## 저장소 구조

```text
.
├── assets/
└── lecture/
    └── XX/
        ├── 강의명_발표자이름.md
        └── 강의명_발표자이름.md
```

- `lecture/`: 주차별 강의 요약, 발표 자료, 핵심 개념 및 질문
- `assets/`: README에 사용하는 이미지

## 자료 업로드 방법

발표자는 본인이 맡은 자료를 해당 주차 폴더에 `.md` 또는 `.pdf` 파일로 업로드합니다.

1. `lecture/##/` 폴더에 업로드합니다.
2. 파일명은 `강의명_이름` 형식을 사용합니다. 예시: `VAE1_홍길동.md`
3. GitHub에서는 해당 폴더로 이동한 뒤 `Add file` → `Create new file` 또는 `Upload files`를 선택합니다.
4. 작성이 끝나면 커밋 메시지를 입력해 저장합니다. 로컬에서 작업하는 경우에는 커밋한 뒤 GitHub에 push합니다.

이미 같은 주차에 다른 사람이 올린 파일은 수정하지 말고, 본인 이름으로 새 파일을 만들어 업로드합니다.

## 기록 가이드

가능하면 다음 내용을 포함합니다.

- 강의 제목 및 원본 링크
- 핵심 개념과 수식, 알고리즘
- 강의 내용 요약
- 이해가 어려웠던 부분과 추가 질문
- 발표자 및 발표일

## 목표

확률 기초부터 시작해 주요 생성 모델의 원리와 서로 간의 관계를 이해하고, Diffusion Model과 Flow Matching을 비롯한 최신 생성 모델 연구를 함께 논의하는 것을 목표로 합니다.
