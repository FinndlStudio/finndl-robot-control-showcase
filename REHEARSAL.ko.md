[← 소개](README.ko.md) · [English](REHEARSAL.md) · [시연 영상 9편](#시연-영상-9편) · [공연 진행](#공연-진행)

# 리허설 노트

## 큐 편집부터 무대 리허설까지

[![한국어 소개 영상 재생. 큐 편집부터 베니와 마이크로덕의 3D 리허설까지.](assets/ko/facility-wide-r04.jpg)](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-ko.mp4)

**[▶ 한국어 소개 영상 · 1분 18초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@1af11cc2b696f0c3fc3389ced6228379a3adae76/assets/facility-wide-r04-ko.mp4)**　[GitHub에서 MP4 열기](assets/facility-wide-r04-ko.mp4)

- **6초**에 베니의 동선을 그립니다. **12초**부터 이동 시간을 정하고 가속도 곡선을 다듬습니다.
- **22초**에 타임라인에서 고개를 돌리는 동작을 끌어 이동 구간에 겹칩니다. **27초**부터 두 눈의 LED 색상을 주황색으로 바꿉니다.
- **32초**에 “Hi, I’m Beni.”를 입력해 음성을 만듭니다. **39초**부터 파형을 보며 마이크로덕의 부리 곡선을 다듬습니다.
- **47초**에 대기 중인 큐를 확인합니다. **52초**에 GO를 누르면 ‘다가가다’와 ‘대답하다’가 함께 시작됩니다. 타임라인과 가상 무대의 움직임을 비교해 보세요.
- **1분 2초**에 다음 두 큐로 넘어갑니다. 베니가 한 번 뛰어오른 뒤 두 로봇이 함께 인사합니다.

## 시연 영상 9편

| 영상 재생 | 살펴볼 장면 | 파일 |
| --- | --- | --- |
| [다가가기](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/the-arrival.mp4) | 34cm 전진과 화답 | [0:06](assets/the-arrival.mp4) |
| [곡선 입장](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4) | 조절점과 가속 곡선 | [0:18](assets/entrance-arc.mp4) |
| [고개 들기](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4) | 고개와 눈빛의 변화 | [0:17](assets/beni-motion.mp4) |
| [박자 맞춤](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4) | 클립을 옮기고 자르기 | [0:18](assets/timeline.mp4) |
| [부리 초안](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beak-auto.mp4) | 울음에 맞춘 부리 곡선 | [0:16](assets/beak-auto.mp4) |
| [밤의 부름](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/night-call.mp4) | 직접 찍은 키프레임 | [0:08](assets/night-call.mp4) |
| [첫 불빛](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4) | 세 시점에서 본 장면 | [0:18](assets/first-light.mp4) |
| [한 바퀴](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/in-the-round.mp4) | 베니의 어깨와 관절 | [0:12](assets/in-the-round.mp4) |
| [다음 큐](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4) | 두 큐의 겹침과 수동 GO | [0:14](assets/call.mp4) |

제목을 누르면 영상이 재생되고, 파일 링크를 누르면 GitHub의 MP4 파일이 열립니다. 아홉 편 모두 영어로 설정한 앱에서 촬영했습니다. *부리 초안*과 *밤의 부름*에는 직접 합성한 울음소리가 들어 있습니다. 나머지 7편은 무음입니다.

## 동선과 시선

**어디서 출발할까요?** 도면 위에 베니를 놓고 처음 바라볼 방향을 지정합니다. 기본적으로 베니의 다음 액션은 베니가 직전에 도착한 곳에서 출발합니다. 무대 뒤에서 기체를 옮기는 장면이라면 이어진 시작점을 끌어 새 기준점을 등록합니다. 실물은 진행자가 그 위치와 방향에 맞게 옮겨 놓아야 합니다.

[![첫 구간은 직선, 다음은 곡선인 무대 도면입니다. 4.20초에 예상되는 베니의 자세가 표시됩니다.](assets/ko/entrance-arc.png)](assets/ko/entrance-arc.png)

**어떤 속도로 지나갈까요?** 경유점을 추가하고 첫 구간은 직선으로 둡니다. 다음 구간은 조절점을 끌어 휘게 만듭니다. 빨간 선이 계획한 동선입니다. 이동 방향과 차체 회전을 각각 정할 수 있습니다. [곡선 입장](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/entrance-arc.mp4) 영상 4초부터 속도 곡선 안쪽의 점을 옮기고, 9초부터 도면에서 결과를 확인합니다.

[![출발할 때 속도가 서서히 올라가고 마지막에 0으로 돌아오는 속도 곡선입니다.](assets/ko/acceleration-dialog.png)](assets/ko/acceleration-dialog.png)

**무엇을 바라볼까요?** 객석 쪽을 계속 보려면 **무대 방향 고정**을, 소품을 지나치면서도 그쪽을 보려면 **지점 응시**를 선택합니다. 원래 4.15m 동선에서 X 0.65m, Y 1.90m를 보도록 설정한 장면입니다. 둘 다 고개 좌우 트랙에서 편집하며 독립 조향과 무대 방위 정보가 필요합니다. 지점 응시에는 위치 정보도 필요합니다. 고개가 돌아가는 범위와 위치·방위 추정 오차에 따라 실제 시선은 달라집니다.

[![이동 트랙과 분리된 고개 좌우 트랙에서 지점 응시 좌표를 지정합니다.](assets/ko/beni-gaze.png)](assets/ko/beni-gaze.png)

## 몸과 고개, 눈빛으로 하나의 동작 만들기

1. **몸 높이**　회전 구간에 몸을 낮춥니다. [몸 낮춤 설정](assets/ko/beni-height.png)에서 첫 동작은 1.20초에 시작해 1.50초간 이어집니다. 다음 클립은 다른 높이로 지정할 수 있습니다.
2. **고개**　[고개 들기](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beni-motion.mp4)에서는 1.50초에 고개 상하 동작을 추가하고 각도를 8°에서 16°로, 길이를 2.50초로 바꿉니다. 여기서는 눈 조명도 같은 시각에 시작합니다. 위치에 따라 조명이 바뀌는 경우는 [10초 주행](assets/ko/fixed-axis-10.png)과 [15초 주행](assets/ko/fixed-axis-15.png)을 비교해 보세요.
3. **눈빛**　한쪽 눈만 바꾸거나 두 눈을 함께 설정합니다. 색상이 바뀌는 순서와 밝기, 주기를 정합니다. 4초짜리 클립에 주기를 2초로 지정하면 색상이 두 바퀴 돕니다.

[![양쪽 눈에 무지개색을 순서대로 적용하고 밝기와 주기를 지정하는 편집창입니다.](assets/ko/color-cycle.png)](assets/ko/color-cycle.png)

## 마이크로덕에 목소리 입히기

음향 클립을 선택해 필요한 구간을 자르고 재생 속도, 음높이 유지 여부, 음량과 페이드를 정합니다. [박자 맞추기](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/timeline.mp4)에서 고개 기울기의 시작을 2.50초에서 1초로 옮깁니다. 고개 좌우 클립의 끝을 6.80초에서 4.27초까지 당기면 회전 길이가 3.27초가 됩니다. 재생 헤드를 앞뒤로 움직이며 파형과 자세를 대조합니다.

[![밤의 부름 음향 편집창에서 파형과 구간, 재생 속도, 페이드를 함께 볼 수 있습니다.](assets/ko/audio-editor.png)](assets/ko/audio-editor.png)

**울기 전에 고개를 갸웃할까요, 울고 나서 갸웃할까요?** 짧은 간격으로도 표정이 달라집니다. 고개 좌우·상하·기울기, 목, 몸의 앞뒤·좌우 기울기와 높이까지 일곱 축에 키프레임을 찍습니다. 부리에는 별도 편집창이 있습니다. 내장 연기 13종으로 표정을 미리 볼 수도 있습니다.

[![고개 상하 곡선의 4.27초 지점과 그때의 마이크로덕 자세가 나란히 보입니다.](assets/ko/head-pitch.png)](assets/ko/head-pitch.png)

**한 음향을 두 가지 방식으로 편집했습니다.**

- [부리 초안](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/beak-auto.mp4)에서는 파형에서 부리 동작을 생성합니다. [반영한 초안](assets/ko/beak-auto.png)에 양 끝을 포함해 401개 지점이 있습니다. 다시 생성할 때 직접 편집한 지점은 보호할 수 있습니다.
- [밤의 부름](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/night-call.mp4)은 적은 수의 점을 직접 찍어 만들었습니다. [이 버전](assets/hand-keyed.png)은 4.27초에 부리가 96% 열립니다. 마지막 두 음을 들으며 부리의 움직임을 보세요.

화면의 시각은 음향을 따릅니다. 소품 유지가 꺼진 사용자 부리 곡선은 제조사 방식을 따라 명령을 보낼 때 0.10초 앞선 값을 읽습니다. 이 프로젝트에서 실물 마이크로덕의 반응 시간을 측정하는 작업은 아직 남아 있습니다.

## 3D 오디션

[다가가기](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/the-arrival.mp4)에서는 두 기체의 거리가 좁혀집니다. 별도 장면인 [첫 불빛](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/first-light.mp4)은 0초부터 [베니](assets/ko/beni27.png), 6초부터 [마이크로덕](assets/ko/duck48.png), 12초부터 [합동 무대](assets/ko/duo48.png)를 보여줍니다. [한 바퀴](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/in-the-round.mp4)는 시점을 회전해 베니 어깨에서 바퀴로 이어지는 관절을 보여줍니다.

[![액션 두 개를 함께 리허설하는 동안 편집창 위에 3D 오디션이 떠 있습니다.](assets/ko/audition-studio.png)](assets/ko/audition-studio.png)

현재 선택한 큐와 재생 중인 큐를 구분해 볼 수 있습니다. 항상 위에 고정한 뒤 편집할 때는 제목 막대만 남도록 접습니다. 다시 펼치면 리허설이 이어진 시점이 보입니다. [3.10초에 접은 모습](assets/ko/audition-folded.png) · [4.32초에 펼친 모습](assets/ko/audition-restored.png) · [베니 관절 보기](assets/ko/orbit66.png)

![고정, 펼치기, 최소화, 닫기만 남은 3D 오디션 제목 막대입니다.](assets/ko/folded.png)

## 공연 진행

[![01번 베니가 GO를 기다리는 공연 모드 대기 화면입니다.](assets/ko/show.png)](assets/ko/show.png)

**[▶ 다음 큐 · 14초](https://cdn.jsdelivr.net/gh/FinndlStudio/finndl-robot-control-showcase@f54e9fec037626be331bde648ad4ab3fcb8924d6/assets/call.mp4)**

액션이 이어지는 시점을 미리 본 영상입니다. 표의 시각은 01번이 시작한 순간부터 계산한 예정값입니다.

| 큐 | 시각 | 다음 큐로 넘어가는 조건 |
| --- | --- | --- |
| 01 · 베니 | 0~8초 | Auto-Continue로 01번 시작 2초 뒤 02번이 합류합니다. |
| 02 · 마이크로덕 | 2~10초 | Auto-Follow로 02번이 끝나면 03번이 시작됩니다. |
| 03 · 베니 | 10~12.5초 | 수동 GO로 설정해 04번에서 기다립니다. |
| 04 · 마이크로덕 | 대기 | 진행자가 GO를 누를 때 시작합니다. |

[동시에 진행되는 두 타이머](assets/ko/call.png)를 확인해 보세요. **액션 연결 미리보기**로 타이밍을 점검하고 **3D 오디션**을 열면 메인 GO로 가상 기체를 움직입니다. 오디션 중에도 긴급 정지와 OSC `/stop`은 작동합니다. 실물 큐를 내기 전에 오디션을 닫고 GO 상태를 확인합니다.

**수동 조종**　[파일럿 연결창](assets/ko/pilot-setup.png)에서 베니에 연결할 방법을 선택합니다. [조종 패널](assets/ko/pilot.png)은 화면 시험을 위해 수신값이 없는 상태로 열었습니다. 실물 베니를 연결한 뒤 정지 상태에서 차체·고개 조향과 회전 자동 감속을 확인합니다. 해당 기체가 큐를 수행할 때는 수동 주행이 잠깁니다.

**외부 연동**　QLab의 네트워크 큐에서 인수 없이 OSC를 한 번 보냅니다. `/go`는 대기 중인 큐, `/cue/01/start`는 앞자리 0을 포함한 해당 번호의 큐를 시작합니다. `/stop`은 공연 정지입니다. GO를 반복 전송하면 매번 새 GO로 처리합니다. TouchDesigner 같은 수신 프로그램은 `/beni/pose`에서 관측 위치·방위를, `/beni/pose/estimate`에서 추정값을 받습니다. 좌표 기준은 `/beni/frame`으로 구분합니다. `/beni/pose/valid`가 0이면 추정값이거나 값이 없는 상태입니다. 미리보기만으로 실물 도착 여부를 알 수는 없습니다.

---

**확인 범위**　예제 큐는 오프라인으로 실행했습니다. 소개 영상에는 앱 화면과 3D 합성 무대가 함께 나옵니다. 베니는 실물 시험을 진행 중이며 마이크로덕의 동작과 음향 타이밍은 소프트웨어에서만 확인했습니다. 앱 소스와 설치 파일은 비공개입니다.

[소개로 돌아가기](README.ko.md) · [모델 출처와 이용 조건](CREDITS.md) · [English](REHEARSAL.md)
