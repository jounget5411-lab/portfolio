# 정은택 · Euntaek Jeong

**경희대학교 전자공학과**　|　디지털 회로 설계 · FPGA · 임베디드 시스템

이벤트 카메라의 회전을 추정하는 반도체와 드론을 따라 움직이는 카메라를 설계했습니다. 자율주행 대회에서는 센서로 얻은 위치 정보를 차량의 조향과 속도 제어에 연결했습니다.

| 대회 | 결과 | 프로젝트 |
|---|---|---|
| 2026 전국 대학생 AI 반도체 회로 설계 경진대회 | **3등** | [이벤트 카메라용 ASIC](https://github.com/jounget5411-lab/aer-hardware-portfolio/tree/main/event-camera-asic) |
| 제9회 국민대학교 자율주행 경진대회 | **114팀 중 8위** | [실차 주행 제어](https://github.com/jounget5411-lab/kookmin-autonomous-driving-portfolio) · [본선 영상](https://www.youtube.com/watch?v=CcfXS3UFL0A&t=15872s) |
| HL FMA 2025 자율주행 경진대회 | **장려상** | [전동차 개조 및 GPS 경로 추종](https://github.com/jounget5411-lab/hlfma-2025-portfolio) |

| [ASIC 배치·배선](https://github.com/jounget5411-lab/aer-hardware-portfolio/tree/main/event-camera-asic) | [Zynq 드론 추적 시연](https://github.com/jounget5411-lab/fpga-drone-portfolio) | [2축 추적 시제품](https://github.com/jounget5411-lab/fpga-drone-portfolio/blob/main/media/demo.mp4) |
|:---:|:---:|:---:|
| <a href="https://github.com/jounget5411-lab/aer-hardware-portfolio/tree/main/event-camera-asic"><img width="188" alt="이벤트 카메라용 ASIC의 최종 배치·배선" src="https://raw.githubusercontent.com/jounget5411-lab/aer-hardware-portfolio/main/event-camera-asic/chip-layout.png"></a> | <a href="https://github.com/jounget5411-lab/fpga-drone-portfolio/blob/main/media/demo.mp4"><img width="334" alt="드론을 감지한 뒤 표적을 따라 회전하는 장치의 10초 시연" src="https://raw.githubusercontent.com/jounget5411-lab/fpga-drone-portfolio/main/assets/demo-preview.gif"></a> | <a href="https://github.com/jounget5411-lab/fpga-drone-portfolio"><img width="186" alt="두 개의 모터로 카메라를 회전시키는 시제품" src="https://raw.githubusercontent.com/jounget5411-lab/fpga-drone-portfolio/main/assets/prototype.jpg"></a> |

## 디지털 회로 설계

### [이벤트 카메라 회전 추정 및 지도 생성 ASIC](https://github.com/jounget5411-lab/aer-hardware-portfolio/tree/main/event-camera-asic)

3인 팀에서 8,192점을 저장하는 지도 회로의 RTL 개발과 SRAM 통합에 참여했습니다. 배치·배선 결과를 비교하며 홀드 보정이 멈춘 두 구역의 셀 점유율이 95%와 93%에 이르는 것을 확인했습니다. **팀 최종안**은 100 MHz 배선 후 분석에서 SS setup과 FF hold 위반이 모두 0건이었습니다.

| 프로젝트 | 맡은 일과 확인한 결과 |
|---|---|
| [AER 주소 압축 회로 · 대회 1차](https://github.com/jounget5411-lab/aer-hardware-portfolio#1차-과제) | 계층형 비트맵 구조인 Hier16을 제안하고 RTL로 구현했습니다. 1,024 × 1,024 입력의 5개 패턴 합계에서 Tile 대비 전송 비트를 **36.6%** 줄였습니다. |
| [32비트 CPU와 행렬 곱셈 가속기](https://github.com/jounget5411-lab/digital-rtl-portfolio) | 5단계 파이프라인의 명령어 간 의존성을 처리하고 4×4 누산기 배열의 연산 결과를 Python 기준값과 비교했습니다. |
| [CMOS 클록 생성기와 곱셈기](https://github.com/jounget5411-lab/vlsi-full-custom-portfolio) | 2인 팀으로 회로도와 레이아웃을 설계했습니다. 기생 성분을 반영한 뒤 링 발진 주파수가 **247.629 → 223.02 MHz**로 변했습니다. |

## FPGA와 임베디드 시스템

### [Zynq 기반 드론 탐지 및 2축 추적](https://github.com/jounget5411-lab/fpga-drone-portfolio)　·　[전체 시연 55초](https://github.com/jounget5411-lab/fpga-drone-portfolio/blob/main/media/demo.mp4)

3인 팀장으로 FPGA 영상 전처리 회로와 검출 좌표 복원, 두 축의 모터 제어를 맡았습니다. 첫 픽셀과 프레임 시작 신호의 한 클록 차이를 바로잡아 화면 출력을 복구했습니다. 사용하지 않는 회로의 클록을 차단한 뒤 감시 모드의 보드 입력 전류가 **625 mA에서 607 mA**로 낮아졌습니다.

| 프로젝트 | 맡은 일과 확인한 결과 |
|---|---|
| [STM32–Zynq 침입 감지 카메라](https://github.com/jounget5411-lab/embedded-intrusion-detection-portfolio) | 4인 팀장으로 촬영과 사진 전송을 맡았습니다. 2,048바이트 단위로 전송 준비 신호를 맞춰 미등록자 사진만 저장하고 대기 상태로 복귀하는 과정을 확인했습니다. |
| [음원 방향 안내 벨트와 수어 장갑](https://github.com/jounget5411-lab/embedded-sensor-fusion-portfolio) | 4인 팀장으로 음원 방향 추정과 보드 3대의 연동을 맡았습니다. 마이크 수집을 DMA 방식으로 바꾼 뒤 **20 ms** 간격으로 프레임 처리가 시작되는 것을 계측했습니다. |
| [음성 명령으로 제어하는 조명](https://github.com/jounget5411-lab/embedded-voice-lighting-portfolio) | 음성 특징 추출, 정수형 분류 모델과 보드 통신을 담당했습니다. SPI 선을 분리했다가 다시 연결하며 UART 전환과 SPI 복귀를 시험했습니다. |

## 자율주행

### [국민대학교 자율주행 경진대회](https://github.com/jounget5411-lab/kookmin-autonomous-driving-portfolio)　·　[본선 실차 영상](https://www.youtube.com/watch?v=CcfXS3UFL0A&t=15872s)

5인 팀장으로 카메라와 라이다의 좌표계를 맞추고 경로 생성 모델을 주행 제어기에 연결했습니다. 출발 시험에서 50 ms마다 올리는 속도 명령값을 0.50에서 0.25로 줄이자 모터 최대 전류가 **15.34 A에서 12.62 A**로 낮아졌습니다. 본선에서 전 구간을 완주했습니다.

### [HL FMA 전동차 개조 및 GPS 경로 추종](https://github.com/jounget5411-lab/hlfma-2025-portfolio)

6인 팀에서 구동 모터 배선과 센서 좌표계 통합, 실차 시험을 맡았습니다. 출발 직후 1 m를 직진하며 차량의 초기 방향을 보정하고, 조향 센서의 출력을 실측해 좌우 조향을 11단계로 설정했습니다.
