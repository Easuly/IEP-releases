<p align="center"><img src="logo.png" width="96" alt="IEP"></p>
<h1 align="center">IEP</h1>
<p align="center">Image Edit Program for Windows, Linux and macOS</p>
<p align="center"><a href="https://github.com/Easuly/IEP-releases/releases/latest"><b>Download</b></a></p>

A fast image editor with local AI. Remove backgrounds, upscale, blur and erase objects. Your images never leave your PC.

- Windows 10 or 11, 64-bit. Presets for NVIDIA GTX 10 to RTX 50. AMD, Intel and CPU also work.
- Linux, 64-bit (x86), and macOS 14 or later on Apple Silicon. These run the AI on the CPU for now, with the lighter models.
- AI models are downloaded once, on first use.
- By using IEP you accept the [Terms of Use](TERMS.md). See also the [Privacy Policy](PRIVACY.md).

---

내 PC에서 돌아가는 AI 이미지 편집 프로그램이에요. 사진은 밖으로 나가지 않아요.

- **배경 제거:** 버튼 한 번으로 지우고, 스마트 브러시나 정밀 브러시로 다듬어요. 정밀 모드는 머리카락과 털 가장자리를 한 번 더 다듬어요.
- **업스케일:** 2배, 4배, 4K, 8K로 키워요. 사진, 일러스트, 화질 복원 중에서 고르면 돼요.
- **벡터:** SVG를 열고, 로고나 그림을 SVG로 변환해 저장해요.
- **블러:** 배경, 전체, 직접 칠한 곳을 흐리게 하거나 모자이크로 가려요.
- **AI 지우개:** 칠한 물체를 없애고 주변에 맞게 채워요.
- **보정 · 자르기 · 일괄 처리**
- **내보내기:** PNG, JPG, WebP, AVIF, TIFF, PDF, SVG, BMP, GIF, ICO

## 설치

[최신 버전](https://github.com/Easuly/IEP-releases/releases/latest)에서 내 컴퓨터에 맞는 파일을 받으세요.

| 운영체제 | 파일 | 설치 |
|---|---|---|
| Windows 10, 11 | `IEP-버전-setup.exe` | 실행하면 설치돼요. 업데이트는 자동이에요. |
| Linux (x86 64비트) | `IEP-버전-linux-x64.AppImage` | `chmod +x`로 실행 권한을 주고 실행해요. 설치가 필요 없어요. |
| Ubuntu, Debian | `IEP-버전-linux-x64.deb` | `sudo apt install ./파일이름.deb` |
| macOS 14 이상 (Apple Silicon) | `IEP-버전-mac-arm64.dmg` | 열어서 IEP를 응용 프로그램 폴더로 옮겨요. |

- **Windows:** 아직 코드 서명이 없어서 "PC 보호" 창이 뜰 수 있어요. 추가 정보 → 실행을 누르면 돼요.
- **macOS:** 같은 이유로 처음 열 때 막혀요. 시스템 설정 → 개인정보 보호 및 보안에서 "그래도 열기"를 누르거나, 터미널에서 `xattr -cr /Applications/IEP.app`을 실행하세요.
- **Linux, macOS:** 지금은 그래픽카드 가속 없이 CPU로 돌아가서, 가벼운 AI 모델만 써요. 새 버전이 나오면 앱이 알려 주고, 받는 건 직접 해요. 인텔 맥은 지원하지 않아요.
- **Linux에서 화면이 비어 보이면** `WEBKIT_DISABLE_DMABUF_RENDERER=1`을 앞에 붙여 실행해 보세요.

사용한 오픈소스는 [THIRD_PARTY.md](THIRD_PARTY.md)에 정리했어요.

앱을 사용하면 [이용약관](TERMS.md)에 동의한 것으로 봐요. 정보를 어떻게 다루는지는 [개인정보처리방침](PRIVACY.md)에 있어요.
