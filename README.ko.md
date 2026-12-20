<p align="center"><img width="100%" src="assets/robotics-facility.png" alt="FINNDL Robotics Facility — 무대 조명 아래 베니와 마이크로덕"></p>

<p align="center"><a href="README.md">English</a> · <a href="#3d-오디션">3D 오디션</a> · <a href="#마이크로덕">마이크로덕</a> · <a href="#베니">베니</a></p>

**FINNDL Robotics Facility**는 공연과 인터랙티브 미디어 아트를 위한 로봇 큐 편집 프로그램입니다. 무대 도면에 등장 동선을 그리고, 소리에 맞춰 표정을 만든 뒤, 객석에서 장면이 어떻게 보일지 미리 확인할 수 있습니다.

아래 영상은 개발 중인 앱에서 진행한 오프라인 리허설입니다. 한 액션에 기체 한 대를 지정하고, 두 기체가 함께 등장할 때는 각자의 액션을 연결합니다.

## 3D 오디션

**First Light** / 베니가 몸을 낮췄다가 고개를 들며 눈빛을 바꿉니다. 마이크로덕은 고개를 갸웃하고 부리를 열어 화답합니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/first-light.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/3d-audition.png">
      <img width="100%" src="assets/first-light.webp" alt="3D 오디션 합동 무대에서 왼쪽의 베니와 오른쪽의 마이크로덕이 각각 01번과 02번 큐를 함께 연기합니다">
    </picture>
  </a>
</p>

**[▶ 재생 · 18초][first-light]** · [합동 무대](assets/3d-audition.png) · [MP4](assets/first-light.mp4)

<p align="center"><a href="assets/beni.png"><img width="49%" src="assets/beni.png" alt="01번 큐 First Light에서 보랏빛 눈으로 고개를 돌리는 베니"></a> <a href="assets/microduck.png"><img width="49%" src="assets/microduck.png" alt="02번 큐 The Answer에서 부리를 열고 고개를 기울인 마이크로덕"></a></p>

같은 6초를 세 번 보여드립니다. **0:00**에는 베니, **0:06**에는 마이크로덕, **0:12**에는 두 기체가 함께 보입니다. 3D 오디션 창을 열면 메인 **GO**가 **AUDITION**으로 바뀝니다. 실물에 동작 명령을 보내지 않고 다음 큐를 연습할 수 있습니다.

## 마이크로덕

**Night Call** / 8초 동안 짧은 울음이 열세 번 들립니다. 가장 작은 소리에는 부리를 얼마나 벌리면 좋을까요?

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/night-call.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/beak.png">
      <img width="100%" src="assets/night-call.gif" alt="재생 위치가 보라색 음향 파형과 초록색 곡선을 지나면서 마이크로덕이 부리를 여닫습니다">
    </picture>
  </a>
</p>

**[▶ 소리와 함께 재생 · 8초][night-call]** · [부리 편집창](assets/beak.png) · [MP4](assets/night-call.mp4)

보라색은 소리의 파형이고 초록색은 부리가 벌어지는 정도입니다. 이 장면에서는 편집점을 직접 찍었습니다. **4.27초**에 부리가 **96%** 열립니다. 파형에서 초안을 자동으로 만들거나 직접 지정한 점을 보호하면서 다듬을 수도 있습니다.

<p align="center"><a href="assets/microduck-timeline.png"><img width="49%" src="assets/microduck-timeline.png" alt="음향과 부리, 고개 상하와 좌우, 기울이기를 다섯 트랙으로 편집하는 타임라인"></a> <a href="assets/head-pitch.png"><img width="49%" src="assets/head-pitch.png" alt="마이크로덕이 고개를 들고 숙이는 각도와 시점을 정하는 곡선 편집창"></a></p>

[다섯 트랙이 있는 타임라인](assets/microduck-timeline.png) · [고개 상하 편집창](assets/head-pitch.png)

마지막 울음 직후에 살짝 고개를 숙이려면 상하 동작의 시점만 옮기면 됩니다. 음향과 부리, 고개 좌우와 기울이기는 각자 정해 둔 박자를 지킵니다.

## 베니

**In the Round** / 카메라가 한 바퀴 도는 동안 베니가 몸을 낮췄다가 다시 일어섭니다. 어깨가 접히는 순간과 바퀴까지 이어지는 얇은 관절을 여러 방향에서 볼 수 있습니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/in-the-round.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/beni-front.png">
      <img width="100%" src="assets/in-the-round.webp" alt="베니를 한 바퀴 돌며 어깨 관절, 바퀴와 후면 배터리를 보여주는 3D 오디션 화면">
    </picture>
  </a>
</p>

**[▶ 재생 · 12초][in-the-round]** · [앞모습](assets/beni-front.png) · [옆모습](assets/beni-side.png) · [뒷모습](assets/beni-rear.png) · [MP4](assets/in-the-round.mp4)

### 곡선을 따라가며 어디를 바라볼까요?

이 장면에서 베니는 **8초 동안 4.15m**를 이동합니다. 동선을 그린 뒤 고개 좌우 트랙에서 무대 위 한 지점을 응시하도록 지정합니다. 시선을 바꿀 때 이동 경로는 그대로 둘 수 있습니다.

<p align="center"><a href="assets/beni-blocking.png"><img width="49%" src="assets/beni-blocking.png" alt="경유점과 곡선 손잡이, 속도 그래프가 보이는 베니 동선 편집창"></a> <a href="assets/beni-gaze.png"><img width="49%" src="assets/beni-gaze.png" alt="이동과 몸 높이 트랙을 둔 채 고개 좌우 트랙에서 지점 응시를 선택한 모습"></a></p>

[동선과 속도 곡선](assets/beni-blocking.png) · [지점 응시 설정](assets/beni-gaze.png)

## Crossing Light

**등장 시간을 5초 늘리면 눈빛은 언제 바뀌어야 할까요?** 이전 리허설에서 베니는 6 × 4m 무대 위의 4.89m 동선을 따라갑니다. 고개는 GO로부터 2초 뒤에 움직이고, 눈빛은 무대 위 특정 지점에서 바뀌어야 합니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/crossing-light.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/stage-preview.png">
      <img width="100%" src="assets/rehearsal.gif" alt="이전 리허설 Crossing Light에서 베니가 무대 위 동선을 따라 움직입니다">
    </picture>
  </a>
</p>

**[▶ 재생 · 24초][crossing-light]** · [편집창](assets/studio.png) · [동선](assets/route-editor.png) · [무대](assets/stage-preview.png) · [MP4](assets/crossing-light.mp4)

| 주행 | 고개 | LED 지점 | LED 시각 |
| --- | ---: | ---: | ---: |
| [10초](assets/eye-led.png) | 2.00초 | 2.50m | 5.07초 |
| [15초](assets/slower-entrance.png) | 2.00초 | 2.50m | 7.61초 |

고개는 같은 박자에 움직입니다. 눈빛은 같은 지점에서 바뀌도록 편집기가 시작 시각을 **2.54초** 늦춥니다.

---

**개발 현황**　FinndlStudio가 Python과 PySide6로 독립 개발하고 있습니다. 영상은 계획된 동작을 보여줍니다. 실물 베니를 대상으로 동작 시점과 정지 위치의 오차를 확인하고 있습니다. 마이크로덕은 시뮬레이션으로 확인한 단계입니다. 공개 저장소에는 소개 자료와 시연 영상을 담았으며 구현 코드는 비공개입니다.

**모델 출처**　베니는 [Open-Beni](CREDITS.md#beni)를, 마이크로덕은 [Pollen Robotics](https://github.com/pollen-robotics/microduck_rl)의 모델을 수정해 사용했습니다. 마이크로덕이 등장하는 자료에는 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko)이 적용됩니다. [출처 및 변경 내역](CREDITS.md)

[first-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/first-light.mp4
[night-call]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/night-call.mp4
[in-the-round]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/in-the-round.mp4
[crossing-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@c4bf88b8a3b4be9207dbb34573e09ccd987593bb/assets/crossing-light.mp4
