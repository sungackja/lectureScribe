# LectureScribe

**강의 영상과 음성을 내 PC에서 녹취하고, 수정한 결과를 문서와 자막으로 저장하는 Windows 프로그램입니다.**

**v0.4.4** · Windows 10/11 x64 · 2026-12-13

이 저장소는 LectureScribe의 제작 내용과 사용 방법, Windows 설치 파일을 제공합니다. 모델·강의 원본·녹취 원문은 포함하지 않습니다.

## 어떤 프로그램인가요?

LectureScribe는 강의 파일을 여러 개 등록하고 NVIDIA GPU, Intel 내장 GPU 또는 CPU로 음성을 텍스트로 바꾸는 데스크톱 앱입니다. 외부 음성 인식 API에 강의를 업로드하지 않고, 사용자의 컴퓨터에서 추론합니다. 녹취를 확인하고 수정한 뒤 공부나 기록에 사용할 수 있습니다.

### 주요 기능

| 기능 | 설명 |
|---|---|
| 영상·음성 등록 | MP4, MP3, WAV, M4A, MKV 파일 추가 및 끌어놓기 |
| 여러 파일 처리 | 대기열에 등록하고 순차 전사 |
| 장치 선택 | NVIDIA GPU, Intel GPU, CPU 자동 선택 및 수동 지정 |
| 전사 엔진 | Whisper 계열 4종은 CUDA, OpenVINO 또는 CPU INT8로 실행하고 Qwen3-ASR-1.7B는 NVIDIA CUDA 사용 |
| 언어 선택 | 한국어, 영어, 일본어, 자동 감지 |
| 진행 상태 | 처리 위치, 경과 시간, 속도와 예상 남은 시간 표시 |
| 녹취 편집 | 문장 검색, 더블클릭 수정, 원본과 수정본 비교 |
| 자동 저장 | 작업 결과를 TXT, DOCX, JSON으로 저장 |
| 추가 내보내기 | TXT, DOCX, SRT, VTT, JSON 지원 |
| 출력 구성 | 전체 텍스트, 타임스탬프 포함, 시간별 노트 |
| 작업 복구 | 재시작 시 대기열 복원, 중지된 작업의 부분 결과 보존 |
| 진단 | CPU, NVIDIA CUDA, Intel OpenVINO GPU 준비 상태와 작업별 오류 로그 확인 |

시간별 노트는 발화를 시간 구간으로 묶는 기능입니다. 내용을 생성하거나 요약하지 않습니다.

## 사용하는 순서

1. [Windows 설치 파일을 내려받아](https://github.com/sungackja/lectureScribe/releases/download/v0.4.4/LectureScribe-v0.4.4-Setup.exe) 실행하고, 설치가 끝나면 LectureScribe를 엽니다.
2. 강의 영상이나 음성 파일을 추가합니다.
3. 모델과 언어를 선택합니다. 처음에는 **Large-v3 Turbo / 한국어 / 자동 선택**을 권장합니다.
4. 모델이 없으면 예상 다운로드 용량과 저장 위치를 확인하고 다운로드에 동의합니다.
5. **전사 시작**을 누르고 완료된 녹취를 확인합니다.
6. 문장을 두 번 클릭해 수정합니다. JSON에는 원본 `text`와 수정본 `edited_text`가 구분되어 저장됩니다.
7. **내보내기**에서 원하는 문서 또는 자막 형식을 선택합니다.

설치 파일은 121.8 MB입니다. 전사 모델은 처음 사용할 때 내려받고 같은 Windows 계정에서 다시 사용할 수 있습니다.

## 지원 모델

| 화면 모델 | 엔진 | 예상 모델 용량 |
|---|---|---:|
| Large-v3 Turbo | faster-whisper / CTranslate2 | 약 1.62 GB |
| Small | faster-whisper / CTranslate2 | 약 0.49 GB |
| Medium | faster-whisper / CTranslate2 | 약 1.54 GB |
| Large-v3 | faster-whisper / CTranslate2 | 약 3.1 GB |
| Qwen3-ASR-1.7B | Qwen-ASR / PyTorch, BF16 | 약 4.7 GB |

용량은 프로그램에 표시하는 추정값이며 실행 환경과 설치 패키지 용량은 별도입니다.

Whisper는 NVIDIA GPU에서 CTranslate2/CUDA를, CPU에서 기본적으로 CTranslate2 INT8을 사용합니다. Intel GPU는 별도의 OpenVINO 모델을 사용합니다. 해당 모델이 이미 저장돼 있다면 **CPU → OpenVINO**를 선택해 다시 내려받지 않고 쓸 수 있습니다.

### 드라이버 확인과 CPU 재시도

- **장치 진단**에서 Windows 그래픽 드라이버 버전과 NVIDIA가 지원하는 최대 CUDA 버전을 확인하세요. NVIDIA 가속은 [CUDA 12 호환 드라이버](https://docs.nvidia.com/cuda/archive/12.8.1/cuda-toolkit-release-notes/index.html)가 필요합니다.
- **NVIDIA 드라이버 업데이트**를 누르면 Windows Update에서 호환되는 그래픽 드라이버를 검색할 수 있습니다. 버전을 확인하고 Windows 설치 마법사를 여세요. 후보가 없으면 [NVIDIA 공식 검색](https://www.nvidia.com/ko-kr/drivers/) 또는 [GeForce MX250용 582.78](https://www.nvidia.com/ko-kr/drivers/details/280039/)을 이용하세요. 설치 후 재부팅하고 다시 검사하세요. **NVIDIA 설치**는 앱의 CUDA 구성 요소를 받는 별도 단계입니다.
- Intel GPU 전사가 실패하면 대기열에서 실패한 파일을 선택하세요. OpenVINO 모델이 저장돼 있고 CPU가 지원되면 **기존 모델로 CPU 재시도** 버튼이 표시됩니다. 해당 파일만 처음부터 다시 전사하며 다른 대기 항목은 유지됩니다. **장치 진단**에서 최근 실패 단계와 오류도 볼 수 있습니다.

### 노트북에서 장치 선택하기

- **자동 선택**은 사용 가능한 NVIDIA GPU를 먼저 찾습니다. 8세대 Intel Core 또는 구형 HD/UHD 500·600 계열에서 CUDA를 쓸 수 없으면 CPU를 우선합니다.
- **GeForce MX250**에서는 **장치 진단 → NVIDIA 설치**가 보이면 가속 구성 요소를 설치하고 **Small → NVIDIA GPU → INT8 + FP32**로 짧은 음성을 전사해 보세요. [CTranslate2 연산 정밀도](https://opennmt.net/CTranslate2/quantization.html)에 따라 사용할 수 있는 항목만 표시합니다. 메모리가 부족하면 CPU를 선택하세요. Qwen은 BF16을 지원하는 NVIDIA GPU가 필요합니다.
- **자동 선택**과 **NVIDIA GPU** 모드는 시작할 때 Windows의 고성능 GPU 목록에서 NVIDIA 장치를 찾아 잠시 연 뒤 CUDA를 초기화합니다. 전원 모드를 변경했다면 **장치 진단 → 장치 다시 검색**을 누릅니다.
- **Windows 고성능 자동 적용**은 설치판에서 기본으로 켜져 있습니다. 자동 선택과 NVIDIA GPU 모드에서는 전사 프로세스를 열기 전에 현재 Windows 계정의 LectureScribe.exe에만 적용합니다. CPU 또는 Intel GPU를 선택하거나 정상 종료하면 이전 설정을 복원합니다. 강제 종료로 설정이 남았을 때는 같은 위치의 프로그램을 다시 열고 정상 종료하세요.
- **장치 진단**에서 고성능 설정의 적용 상태를 확인하거나 자동 적용을 끌 수 있습니다. 그래픽 기본 설정과 CUDA 사용 가능 여부는 별도로 표시합니다. GPU가 계속 보이지 않으면 Windows 장치 관리자에서 외장 GPU와 드라이버 상태를 확인하세요.
- 진단의 `nvidia_wake.opened`는 NVIDIA 그래픽 장치를 열었는지, `cuda_install_available`은 구성 요소를 설치할 수 있는지, `gpu_ready`는 CUDA가 준비됐는지 알려줍니다. 실제 추론은 전사가 완료된 후 확인할 수 있습니다.
- **연산 장치**에서 NVIDIA GPU, Intel 내장 GPU 또는 CPU를 직접 지정할 수 있습니다. 전사에 실패하면 **장치 진단 → 진단 복사**로 인식된 장치와 상태를 확인하세요.

Whisper 계열에는 beam size, VAD, 전문용어 설정을 적용할 수 있습니다. 기본 beam size는 5입니다. Qwen은 별도 실행 환경을 사용하고 음성을 60초씩 나누어 처리합니다. Qwen의 타임스탬프는 청크 범위이며, Whisper 설정인 beam size·VAD·전문용어는 Qwen에 적용되지 않습니다.

## 설치와 실행 환경

실제 검증 환경은 **Windows 11 Pro x64 / Intel Core i5-14400F / RAM 48GB / RTX 5060 Ti 8GB급**입니다. 이는 검증한 PC의 사양이며 최소 요구 사양을 의미하지 않습니다. Intel Core i5-14400F에는 내장 GPU가 없어 Intel GPU 추론은 이 PC에서 실기기로 시험하지 못했습니다. Intel GPU를 사용할 때는 호환되는 Intel 그래픽 드라이버가 필요합니다.

[Windows 10/11 x64 설치 파일 다운로드 · v0.4.4 · 121.8 MB →](https://github.com/sungackja/lectureScribe/releases/download/v0.4.4/LectureScribe-v0.4.4-Setup.exe)

앱을 종료하고 `LectureScribe-v0.4.4-Setup.exe`를 실행합니다. 같은 Windows 계정에 등록된 이전 설치판은 먼저 제거하며 사용자 데이터 폴더의 녹취와 모델, 설정은 그대로 둡니다. 실행 파일이 사용 중이거나 이전 버전 제거에 실패하면 업데이트가 중단됩니다. ZIP으로 직접 압축 해제한 폴더는 자동으로 삭제하지 않습니다.

CPU와 Intel GPU용 실행 환경이 포함돼 있습니다. Intel GPU를 사용하려면 호환 드라이버가 필요합니다. NVIDIA 가속에 필요한 구성 요소가 없으면 앱에서 동의를 받고 약 1.26 GB를 한 번 내려받습니다. 중단된 다운로드는 이어받으며 설치 전에 SHA-256을 확인합니다.

개발 소스가 있는 경우 다음 스크립트를 사용합니다.

| 목적 | 실행 방법 |
|---|---|
| 기본 개발 환경 설치 | Python 3.11 x64 환경에서 `setup.bat` |
| 앱 실행 | `run.bat` |
| Qwen 실행 환경 설치 | Python 3.12 또는 uv 준비 후 `setup_qwen.bat` |
| Windows 실행 파일 빌드 | `build.bat` |
| Windows 설치 파일 빌드 | `build.bat` 실행 후 Inno Setup 6으로 `tools\LectureScribe.iss` 컴파일 |
| GPU 진단 | `.venv\Scripts\python.exe main.py --diagnose` |
| 자동 검사 | `.venv\Scripts\python.exe -m unittest discover -s tests -v` |

Whisper용으로 시스템에 CUDA Toolkit, PyTorch 또는 FFmpeg를 따로 설치할 필요는 없습니다. **Qwen은 PyTorch를 포함한 별도 실행 환경이 필요합니다.**

## 어떻게 만들었나요?

Python으로 화면, 전사 작업, 저장·내보내기 기능을 나누어 구현했습니다.

```text
강의 파일 추가
    ↓
PyAV로 파일 길이와 오디오 정보 확인
    ↓
대기열에서 파일을 순차 처리
    ↓
별도 전사 프로세스에서 Whisper 또는 Qwen 실행
    ↓
발화별 결과와 진행 상태를 앱 화면으로 전달
    ↓
TXT · DOCX · JSON 자동 저장
    ↓
사용자가 검색·수정하고 문서·자막으로 내보내기
```

| 구성 | 역할 |
|---|---|
| PySide6 / Qt | 데스크톱 화면, 파일 등록, 대기열, 녹취 편집 |
| faster-whisper / CTranslate2 | Whisper 모델의 CUDA 또는 CPU INT8 추론 |
| OpenVINO GenAI | Intel GPU에서 Whisper 실행 및 CPU에서 기존 OpenVINO 모델 재사용 |
| Qwen-ASR / PyTorch | Qwen 모델의 CUDA/BF16 추론 |
| PyAV | 영상·음성 파일의 미디어 정보와 오디오 처리 |
| python-docx | Word 문서 생성 |
| PyInstaller · Inno Setup | Windows 실행 파일 빌드 및 설치 파일 제작 |

화면과 전사 작업을 별도 프로세스로 분리해 장치 추론 오류가 화면까지 종료시키는 것을 줄였습니다. 같은 작업 프로세스에서 모델을 재사용하며, JSON은 임시 파일에 작성한 뒤 교체합니다. 중지 시 저장된 부분 결과를 보존하고, 재시도는 파일 처음부터 새 작업으로 처리합니다.

주요 개발 파일은 `main.py`, `lecturescribe/gui.py`, `worker.py`, `models.py`, `media.py`, `exporters.py`, `storage.py`, `diagnostics.py`입니다. Qwen 전용 작업자는 `tools/qwen_worker.py`에 있습니다.

## 실제 측정 결과

개발 과정의 비교 기록에는 **약 29.8분 강의 한 편**을 세 모델로 전사한 결과가 있습니다.

| 모델 | GPU 전사 시간 | RTF | CLOVA 참고 텍스트와 CER | CLOVA 참고 텍스트와 WER |
|---|---:|---:|---:|---:|
| Large-v3 Turbo | 45.7초 | 0.025 | 6.2% | 14.0% |
| Large-v3 | 185.7초 | 0.104 | 7.2% | 16.9% |
| Qwen3-ASR-1.7B | 394.4초 | 0.221 | 5.8% | 15.2% |

측정 GPU는 RTX 5060 Ti입니다. Whisper는 FP16, Qwen은 BF16을 사용했습니다. RTF는 전사 시간 ÷ 음성 길이이며 작은 값일수록 빠릅니다. 모델 다운로드 시간은 포함하지 않습니다. Qwen은 모델 로딩 17.8초를 포함하면 총 412.2초였고, 60초 청크를 순차 처리했습니다.

**CLOVA 텍스트는 정답지가 아닙니다.** CER과 WER은 참고 텍스트와의 차이를 나타내며 음성 인식의 절대 정확도 점수가 아닙니다. 한국어 띄어쓰기와 화자 표기 차이도 WER에 영향을 줍니다. 한 강의의 결과로 다른 강의의 속도나 정확도를 보장하지 않습니다.

CPU 성능은 Intel Core i5-14400F에서 Large-v3 Turbo INT8로 한국어 음성 47.1초를 처리했을 때 추론 14.4초(RTF 0.306)였습니다. CPU로도 실시간보다 빠르게 끝났지만, 이 수치는 짧은 테스트 음성 결과라 다른 프로세서나 긴 강의의 속도를 보장하지 않습니다.

기존 검증 기록에는 한국어 합성 음성 약 47초의 WAV/MP4 GPU 전사, 자동 문서 저장, 편집·중지·재시도, 오류 후 다음 파일 처리, 패키징된 EXE의 오프라인 전사와 화면 렌더 검사가 포함되어 있습니다. v0.4.1에서는 설치와 제거, 약 47초의 한국어 합성 음성을 활용한 CPU OpenVINO 및 RTX 5060 Ti CUDA 전사를 확인했습니다.

v0.4.2는 v0.4.1에서 업그레이드와 사용자 파일 보존을 확인했습니다. RTX 5060 Ti에서 INT8 + FP32, FP32, FP16으로 한국어 샘플을 전사했습니다. MX250의 연산 지원 목록과 Optimus 장치 선택은 모의 환경에서 검증했습니다. 실제 MX250 노트북과 Intel GPU는 추가 확인이 필요합니다.

## 저장 위치와 개인정보

기본 저장 위치는 `%LOCALAPPDATA%\LectureScribe`입니다.

```text
LectureScribe/
├─ runtimes/               선택 설치한 NVIDIA 구성 요소
├─ models/                 다운로드한 전사 모델
├─ qwen-asr-env/            Qwen 전용 실행 환경
├─ jobs/작업ID/
│  ├─ transcript.json       원본·수정 발화와 작업 정보
│  ├─ transcript.txt        자동 저장 텍스트
│  ├─ transcript.docx       자동 저장 Word
│  └─ error.log             오류 발생 시 작업 로그
├─ logs/                   앱·작업 프로세스 로그
├─ state.json              대기열과 설정
└─ diagnostics.json        GPU 진단 결과
```

모델을 내려받은 뒤 전사는 로컬 모델로 수행합니다. 모델 다운로드와 실행 환경 설치에는 인터넷이 필요합니다. 강의 파일을 전사 API로 전송하지 않고, 모델 Hub telemetry를 비활성화하도록 설정했습니다. 녹취·로그·상태 파일은 로컬에 남으므로 직접 관리할 수 있습니다.

## 현재 한계와 후속 기능

- 오인식과 누락이 가능하므로 중요한 문장과 전문용어는 원음과 대조해야 합니다.
- 다른 GPU·PC, 다양한 소음과 화자, 2시간 수준의 장시간 전사는 추가 검증이 필요합니다.
- Small·Medium 및 INT8 혼합 정밀도의 실제 품질·속도는 별도 검증이 필요합니다.
- 중단한 위치에서 이어하기는 미구현입니다. 재시도는 처음부터 진행합니다.
- 앱 내부 영상 재생, 타임스탬프 클릭 재생, 오디오 트랙 선택은 후속 기능입니다. 현재 첫 번째 오디오 트랙을 사용합니다.
- Qwen 청크 타임스탬프는 단어·문장 단위 정밀 자막을 위한 정렬 결과가 아닙니다.

## 버전별 제작 내용

| 버전 | 주요 변경 |
|---|---|
| [0.4.4](https://github.com/sungackja/lectureScribe/releases/tag/v0.4.4) | NVIDIA 드라이버 호환성 진단 및 업데이트 검색, Intel GPU 실패 시 기존 모델로 CPU 재시도, 최근 오류 표시 |
| [0.4.3](https://github.com/sungackja/lectureScribe/releases/tag/v0.4.3) | Windows 고성능 그래픽 설정 자동 적용, 장치 전환 및 정상 종료 시 원래 설정 복원, 장치 진단에 자동 적용 옵션 추가 |
| [0.4.2](https://github.com/sungackja/lectureScribe/releases/tag/v0.4.2) | MX250 등 FP16을 사용할 수 없는 GPU 지원, 고성능 NVIDIA 그래픽 장치 열기, 이전 설치판 자동 제거 |
| [0.4.1](https://github.com/sungackja/lectureScribe/releases/tag/v0.4.1) | Windows 설치 파일 경량화, NVIDIA 선택 설치, Optimus 장치 검색 개선, 구형 노트북 CPU 우선 선택, OpenVINO 모델 재사용과 진단 개선 |
| 0.4.0 | NVIDIA·Intel GPU·CPU 자동 선택 및 수동 지정, CPU INT8 Whisper, Intel GPU OpenVINO Whisper |
| 0.3.0 | Qwen3-ASR-1.7B 추가, 전용 실행 환경 연결, 기존 모델 캐시 재사용 |
| 0.2.2 | 다운로드 바이트 집계 보완, Windows 콘솔의 UTF-8 결과 기록 개선 |
| 0.2.1 | 모델 다운로드 콜백 호환성 수정 |
| 0.2.0 | 앱 버전 표시, 모델 다운로드 진행 정보, 버전별 배포 파일 이름 |
| 0.1.0 | 로컬 GPU 전사, 대기열, 녹취 편집, 자동 저장과 내보내기 |

이 소개는 로컬 소스와 기존 README·변경 이력·검증 결과·강의 비교 기록을 확인해 작성했습니다. 소스나 실행 파일을 배포할 때는 Qt, NVIDIA 런타임, 모델과 각 의존성의 원본 라이선스 고지를 함께 확인해야 합니다.


