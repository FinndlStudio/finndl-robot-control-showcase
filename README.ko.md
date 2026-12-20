<p align="center"><img width="100%" src="assets/robotics-facility.png" alt="FINNDL Robotics Facility — 무대 조명 아래 베니와 마이크로덕"></p>

<p align="center"><a href="README.md">English</a> · <a href="#큐-편집">큐 편집</a> · <a href="#공연-모드">공연 모드</a> · <a href="#3d-오디션">3D 오디션</a></p>

**FINNDL Robotics Facility**는 공연과 인터랙티브 미디어 아트를 위한 로봇 큐 편집 프로그램입니다. 무대 도면에 베니의 동선을 그립니다. 베니가 모퉁이를 돌 때 고개를 들고 눈빛을 바꾸면, 마이크로덕이 짧은 울음으로 답합니다.

아래 여덟 편은 개발 중인 앱에서 기체를 연결하지 않고 녹화한 편집과 리허설 장면입니다. **움직이는 화면을 누르면 전체 영상이 열립니다.**

## 큐 편집

위쪽 **액션 목록**에서 공연 순서와 각 액션을 맡을 로봇 한 대를 정합니다. 아래쪽 **타임라인**에서는 그 로봇이 할 동작을 트랙에 놓습니다. 오른쪽 **무대 도면**과 **속성**에는 선택한 동작의 위치와 설정이 표시됩니다.

[![마이크로덕의 02번 액션을 선택한 편집 화면. 위쪽에 액션 다섯 개와 무대 도면, 아래쪽에 음향과 부리, 고개 동작을 배치한 타임라인이 보입니다.](assets/cue-sheet.png)](assets/cue-sheet.png)

### 01　동선과 가감속

**베니가 무대 중앙을 조금 더 크게 돌아 나오게 하려면?** 직선으로 경유점을 지난 뒤, 도착점에 달린 손잡이를 당겨 곡선을 넓힙니다. 출발점과 도착점은 그대로 두고 동선 길이를 **4.15m에서 4.41m**로 늘립니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/entrance-arc.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/entrance-arc.png">
      <img width="100%" src="assets/entrance-arc.webp" alt="베니의 곡선 손잡이를 옮기고 가감속 그래프를 조절한 뒤 무대에서 이동을 미리 봅니다">
    </picture>
  </a>
</p>

**[▶ 동선 편집 · 18초][entrance-arc]** · [가감속 곡선](assets/acceleration.png) · [무대 미리보기](assets/entrance-arc.png) · [MP4](assets/entrance-arc.mp4)

같은 8초 안에서 어느 구간을 천천히 지날지도 정할 수 있습니다. **0:04**부터 가감속 곡선의 점을 옮기고, **0:09**부터 고개와 몸 높이 동작이 동선의 어느 지점에서 시작되는지 확인합니다.

### 02　동작과 음향

**이동을 시작한 지 1.5초 뒤, 베니가 고개를 들며 양쪽 눈의 색을 바꿉니다.** 동작 추가 메뉴에서 고개 상하를 선택해 목표 각도를 8°에서 16°로, 동작 길이를 1초에서 2.5초로 바꿉니다. 같은 시점에 눈 LED 패턴을 추가하고 2초마다 색상이 한 바퀴 돌도록 설정합니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/beni-motion.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/color-cycle.png">
      <img width="100%" src="assets/beni-motion.webp" alt="고개 상하 동작의 각도와 길이를 편집하고 별도 트랙에 양쪽 눈의 색상 순환 패턴을 추가합니다">
    </picture>
  </a>
</p>

**[▶ 동작 편집 · 17초][beni-motion]** · [눈 LED 설정](assets/color-cycle.png) · [적용한 트랙](assets/motion-complete.png) · [MP4](assets/beni-motion.mp4)

동작마다 편집 도구가 다릅니다. 눈 LED는 좌우 눈과 색상 순서, 밝기를 고르면서 결과를 봅니다. 음향은 파형에서 사용할 구간을 정하고 음높이 유지 여부, 재생 속도, 페이드와 음량을 정합니다.

<p align="center"><a href="assets/led-editor.png"><img width="46%" src="assets/led-editor.png" alt="베니의 두 눈에 같은 색을 적용하고 여섯 색을 순환하는 LED 편집창"></a> <a href="assets/audio-editor.png"><img width="49%" src="assets/audio-editor.png" alt="Night call 음원의 구간, 음높이 유지, 페이드와 음량을 정하는 음향 편집창"></a></p>

### 03　타임라인

**울음소리가 가장 또렷한 순간에 고개 돌리기를 끝내 봅니다.** 02번 액션에는 음향, 부리, 고개 상하, 좌우, 기울이기까지 다섯 트랙이 있습니다. 보라색 음향 파형을 보면서 초록색 동작 막대의 위치와 길이를 맞춥니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/timeline.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/timeline-trim.png">
      <img width="100%" src="assets/timeline.webp" alt="기울이기 막대를 좌우 회전의 시작에 맞추고 좌우 회전의 끝을 재생 헤드에 붙인 뒤 타임라인을 확대합니다">
    </picture>
  </a>
</p>

**[▶ 타임라인 편집 · 17초][timeline]** · [4.27초에 맞춘 끝점](assets/timeline-trim.png) · [MP4](assets/timeline.mp4)

- **이동**　기울이기 막대 전체를 끌어 시작을 2.50초에서 좌우 회전이 시작되는 **1.00초**에 맞춥니다.
- **길이 조절**　좌우 회전 막대의 오른쪽 끝만 재생 헤드에 붙입니다. **4.27초**에 동작이 끝나므로 길이는 **3.27초**가 됩니다.
- **확인**　재생 헤드를 앞뒤로 움직이고 눈금을 확대해 음향과 부리가 원래 박자를 유지하는지 확인합니다.

## 공연 모드

**한 번의 GO로 어디까지 이어질까요?** 편집 패널을 닫고 공연 모드로 전환하면 액션 목록과 실행 중인 동작, 다음 GO 번호를 한 화면에서 볼 수 있습니다. 이 예제에서는 베니와 마이크로덕에 각각 액션을 배정하고 두 액션이 6초 동안 겹치도록 연결했습니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/call.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/call.png">
      <img width="100%" src="assets/call.webp" alt="액션 연결 미리보기에서 01번과 02번의 진행 표시가 6초간 함께 움직이고 03번이 이어집니다. 다음 수동 GO는 04번입니다">
    </picture>
  </a>
</p>

**[▶ 연결 타이밍 미리보기 · 14초][call]** · [대기 화면](assets/show.png) · [동시 진행 화면](assets/call.png) · [MP4](assets/call.mp4)

| 큐 | 장면의 시각 | 다음 액션으로 넘어가는 조건 |
| --- | --- | --- |
| 01 · 베니 | 0~8초 | **Auto-Continue**로 출발 2초 뒤에 02번을 부릅니다. |
| 02 · 마이크로덕 | 2~10초 | **Auto-Follow**로 울음과 동작이 끝나면 03번을 부릅니다. |
| 03 · 베니 | 10~12.5초 | 짧게 답한 뒤 **수동 GO**를 기다립니다. |
| 04 · 마이크로덕 | 다음 GO | 배우가 신호를 주면 오퍼레이터가 시작합니다. |

**액션 연결 타이밍 미리보기**에서는 큐가 겹치거나 넘어가는 시점을 확인합니다. 두 로봇이 그 순간 어떤 자세를 취하는지는 **3D 오디션**에서 볼 수 있습니다.

## 3D 오디션

**First Light** / 베니가 몸을 낮췄다가 고개를 들며 눈빛을 바꿉니다. 마이크로덕은 고개를 갸웃하고 부리를 열어 화답합니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/first-light.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/3d-audition.png">
      <img width="100%" src="assets/first-light.webp" alt="3D 오디션 합동 무대에서 왼쪽의 베니와 오른쪽의 마이크로덕이 각각 01번과 02번 큐를 함께 연기합니다">
    </picture>
  </a>
</p>

**[▶ 재생 · 18초][first-light]** · [합동 무대](assets/3d-audition.png) · [마이크로덕 옆모습](assets/microduck-side.png) · [MP4](assets/first-light.mp4)

<p align="center"><a href="assets/beni.png"><img width="49%" src="assets/beni.png" alt="01번 큐 First Light에서 보랏빛 눈으로 고개를 돌리는 베니"></a> <a href="assets/microduck.png"><img width="49%" src="assets/microduck.png" alt="02번 큐 The Answer에서 부리를 열고 고개를 기울인 마이크로덕"></a></p>

같은 6초를 세 번 보여드립니다. **0:00**에는 베니, **0:06**에는 마이크로덕, **0:12**에는 두 기체가 함께 보입니다. 3D 오디션 창을 열면 메인 **GO**가 **AUDITION**으로 바뀝니다. 실물에 동작 명령을 보내지 않고 다음 큐를 연습할 수 있습니다.

## 마이크로덕

**Night Call** / 8초 동안 짧은 울음이 열세 번 들립니다. 가장 작은 소리에는 부리를 얼마나 벌리면 좋을까요?

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/night-call.mp4">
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
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/in-the-round.mp4">
    <picture>
      <source media="(prefers-reduced-motion: reduce)" srcset="assets/beni-front.png">
      <img width="100%" src="assets/in-the-round.webp" alt="베니를 한 바퀴 돌며 어깨 관절, 바퀴와 후면 배터리를 보여주는 3D 오디션 화면">
    </picture>
  </a>
</p>

**[▶ 재생 · 12초][in-the-round]** · [앞모습](assets/beni-front.png) · [옆모습](assets/beni-side.png) · [뒷모습](assets/beni-rear.png) · [MP4](assets/in-the-round.mp4)

### 곡선을 따라가며 어디를 바라볼까요?

앞에서 곡선을 넓히기 전, 베니는 **8초 동안 4.15m**를 이동합니다. 동선을 그린 뒤 고개 좌우 트랙에서 무대 위 한 지점을 응시하도록 지정합니다. 시선을 바꿀 때 이동 경로는 그대로 둘 수 있습니다.

<p align="center"><a href="assets/beni-blocking.png"><img width="49%" src="assets/beni-blocking.png" alt="경유점과 곡선 손잡이, 속도 그래프가 보이는 베니 동선 편집창"></a> <a href="assets/beni-gaze.png"><img width="49%" src="assets/beni-gaze.png" alt="이동과 몸 높이 트랙을 둔 채 고개 좌우 트랙에서 지점 응시를 선택한 모습"></a></p>

[동선과 속도 곡선](assets/beni-blocking.png) · [지점 응시 설정](assets/beni-gaze.png)

## Crossing Light

**등장 시간을 5초 늘리면 눈빛은 언제 바뀌어야 할까요?** 이전 리허설에서 베니는 6 × 4m 무대 위의 4.89m 동선을 따라갑니다. 고개는 GO로부터 2초 뒤에 움직이고, 눈빛은 무대 위 특정 지점에서 바뀌어야 합니다.

<p align="center">
  <a href="https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/crossing-light.mp4">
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

**모델 출처**　베니는 [Open-Beni](CREDITS.md#beni)를, 마이크로덕은 [Pollen Robotics](https://github.com/pollen-robotics/microduck_rl)의 공식 메시를 경량화해 사용했습니다. 마이크로덕이 등장하는 자료에는 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ko)이 적용됩니다. [출처 및 변경 내역](CREDITS.md)

[first-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/first-light.mp4
[night-call]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/night-call.mp4
[in-the-round]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/in-the-round.mp4
[crossing-light]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/crossing-light.mp4
[entrance-arc]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/entrance-arc.mp4
[beni-motion]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/beni-motion.mp4
[timeline]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/timeline.mp4
[call]: https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@d1f6b4460f0db778a6278fd2ef5fc0d1fd948900/assets/call.mp4
