# 남정현 · Jung Hyun Nam

[GitHub 프로필](https://github.com/rkttu) · [기술 블로그](https://devwrite.ai) · [닷넷데브](https://forum.dotnetdev.kr)

기존 시스템을 버리지 않고 새 환경에서도 쓸 수 있는지 확인합니다. 작동하는 예제와 문서를 만들어, 다른 개발자가 결과를 검증하고 이어서 개발할 수 있게 하는 데 관심이 있습니다.

## 대표 사례

### 식탁보

국내 금융·공공 사이트를 이용하려다 보면 그때만 필요한 프로그램을 평소 쓰는 PC에 설치해야 할 때가 있습니다. 식탁보는 지원 사이트를 고르고, 필요한 프로그램과 브라우저를 Windows Sandbox 안에서 시작하도록 흐름을 단순화했습니다. 지원 사이트와 Windows 환경에는 제약이 있습니다.

[릴리스와 지원 범위](https://github.com/yourtablecloth/TableCloth/releases)

### HwpLibSharp

한글 문서가 남아 있는데 업무 소프트웨어는 .NET으로 작성되는 경우가 있습니다. Java의 hwplib를 C#으로 옮겨 .NET 애플리케이션이 HWP 파일을 직접 다룰 수 있게 했습니다. 배포된 라이브러리는 문서 처리에 쓰이며, 모든 문서의 화면 재현을 보장하는 뷰어는 아닙니다.

[NuGet 패키지](https://www.nuget.org/packages/HwpLibSharp)

### LeanSteady와 AideHQ

AI 에이전트의 작업 환경을 매번 초기 상태에서 시작하고, 필요한 결과만 밖으로 꺼내는 구조를 연구합니다. 공개된 LeanSteady는 .NET과 Wasmtime 위에서 준비된 리눅스 커널과 파일시스템을 실행하는 엔진입니다. AideHQ는 이 엔진 위에 작업 환경 선택과 수명 관리를 얹으려는 후속 설계이며, 엔진의 현재 기능과 구분합니다.

[엔진 소스와 사용 문서](https://github.com/rkttu/LeanSteady)

## 공개 프로젝트 목록

개인 저장소와 함께 참여한 커뮤니티 프로젝트를 주제별로 정리했습니다.

### 격리 실행과 가상화

- [**식탁보 (TableCloth)**](https://github.com/yourtablecloth/TableCloth): 한국 금융·공공 웹사이트에서 요구하는 보안 프로그램을 일상 Windows 환경과 분리해 사용할 수 있도록 돕는 도구입니다.
- [**macSandbox**](https://github.com/yourtablecloth/macSandbox): macOS에서 일회용 Windows 환경을 여는 도구입니다. 게스트 디스크와 호스트 공유 폴더의 수명은 구분합니다.
- [**LeanSteady**](https://github.com/rkttu/LeanSteady): Wasmtime과 .NET을 기반으로 준비된 리눅스 커널과 파일시스템을 실행하는 엔진입니다. AideHQ의 실행 기반으로 구상하고 있습니다.

### AI 개발과 명세

- [**humanizer-ko**](https://github.com/rkttu/humanizer-ko): 한국어 초안의 표현을 다듬는 에이전트 스킬입니다.
- [**Seed Synthesis**](https://github.com/rkttu/seed-synthesis): 기존 코드에서 동작을 파악하고 명세와 구현 작업으로 정리하는 도구입니다.
- [**wasm-skill**](https://github.com/rkttu/wasm-skill): WebAssembly 빌드와 검증을 에이전트 작업으로 구성합니다.
- [**technical-feasibility-skills**](https://github.com/rkttu/technical-feasibility-skills): 기술적 가능성과 제약을 구현 전에 점검하는 스킬 모음입니다.
- [**Wasm Shipping Bundle**](https://github.com/rkttu/wasm-shipping-bundle): 배송비 규칙을 WebAssembly 모듈로 표현하고 여러 호스트에서 호출하는 예제입니다.

### .NET 개발 환경과 상호운용

- [**C# Auto Build**](https://github.com/rkttu/vscode-csharp-autobuild): VSCodium 등에서 C# 개발과 빌드·디버깅 흐름을 지원합니다.
- [**Cadenza**](https://github.com/rkttu/cadenza): 파일 기반 C#으로 작은 도구와 서비스를 만드는 예제 모음입니다.
- [**dotnet-fba-templates**](https://github.com/dotnetdev-kr/dotnet-fba-templates): .NET 파일 기반 앱을 시작할 때 쓸 수 있는 설치형 템플릿입니다.
- [**DotNetPy**](https://github.com/rkttu/dotnetpy): 신뢰할 수 있는 Python 코드를 .NET 애플리케이션에 통합하기 위한 상호운용 도구입니다.
- [**wsl-sdk-com**](https://github.com/wslhub/wsl-sdk-com): PowerShell, VBA 등 COM을 사용할 수 있는 환경에서 WSL과 연동합니다.
- [**cbodotnet**](https://github.com/dotnetdev-kr/cbodotnet): 공개 소스에서 .NET을 빌드하는 과정을 다루는 커뮤니티 프로젝트입니다.

### 레거시와 시스템 도구

- [**HwpLibSharp**](https://github.com/rkttu/hwplibsharp): Java 기반 hwplib를 C#으로 옮긴 HWP 문서 처리 라이브러리입니다.
- [**AdmxParser**](https://github.com/rkttu/AdmxParser): Windows 그룹 정책의 ADMX/ADML 정의를 읽습니다.
- [**AdmxCodeGen**](https://github.com/rkttu/AdmxCodeGen): 그룹 정책 정의를 바탕으로 코드를 생성합니다.
- [**AdmxPolicyManager**](https://github.com/rkttu/AdmxPolicyManager): ADMX 기반 그룹 정책을 다루는 관리 도구입니다.
- [**ReflectionIPAddress**](https://github.com/rkttu/ReflectionIPAddress): 외부에서 관측되는 공인 IP 주소를 확인합니다.
- [**WebsockifySharp**](https://github.com/rkttu/WebsockifySharp): WebSocket 클라이언트와 TCP 서비스 사이를 연결하는 .NET 브리지입니다.
- [**Experimental.System.Messaging**](https://github.com/dotnetdev-kr/Experimental.System.Messaging): 최신 .NET에서 Windows MSMQ 기반 코드를 이어 쓰는 방법을 실험합니다.

### 닷넷데브와 커뮤니티

- [**Discourse Category Feed**](https://github.com/dotnetdev-kr/discourse-category-feed): Discourse 카테고리의 프로젝트 글과 썸네일을 피드로 보여주는 테마 컴포넌트입니다.
- [**DotNetDevLottery**](https://github.com/dotnetdev-kr/DotNetDevLottery): 행사 참가자 목록으로 브라우저에서 추첨을 진행합니다.
- [**disc**](https://github.com/rkttu/disc): Discourse 포럼과 연동하는 명령줄 도구입니다.
