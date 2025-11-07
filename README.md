# 🏠 Life Assist Monorepo

## 🎯 첫번째 프로젝트 개요: Voice Kitchen

Life Assist의 첫 번째 애플리케이션인 Voice Kitchen은 핸즈프리 AI 요리 코치 프로젝트입니다. 사용자가 소셜 미디어(YouTube/TikTok) 링크를 제공하면, AI (Gemini)가 레시피를 분석하여 음성 명령 기반의 단계별 디지털 요리책으로 변환해 줍니다.

### 🏗️ 아키텍처 및 기술 스택

본 프로젝트는 Nx를 기반으로 하는 모노레포 구조로, 세 가지 주요 애플리케이션과 하나의 공유 라이브러리로 구성됩니다.

| 구성 요소| 기술 스택 | 경로 | 역할
| --- | --- | --- | ---
| voicekitchen-backend | NestJS, TypeScript | apps/voicekitchen-backend | API 엔드포인트 제공
| voicekitchen-admin | Next.js, React, TypeScript | apps/voicekitchen-admin |  관리자 및 웹 프론트엔드 (백엔드 테스트용 UI 포함)
| voicekitchen-client | Flutter | apps/voicekitchen-client | 크로스 플랫폼 모바일 클라이언트
| models | TypeScript Interface | libs/models |백엔드/프론트엔드 간 공유 데이터 타입 정의

### 💡아키텍처 태그(Tags) 정의

    Nx Tags는 프로젝트 간의 의존성 경계를 정의하고 빌드 범위를 지정하기 위한 핵심 메타데이터입니다.
    
    | 태그 유형 | 이름 | 역할 | 적용 프로젝트
    | --- | --- | --- | ---
    | **Scope** | scope:backend | 백엔드 서비스 영역 | voicekitchen-backend
    |       | scope:admin | 관리자 웹/프론트엔드 영역 | voicekitchen-admin
    |       | scope:client | 모바일/크로스플랫폼 클라이언트 영역 | voicekitchen-client
    |       | scope:shared | 공유 라이브러리 영역 | libs/models
    | **Type**  | type:api | 외부 노출 API 엔드포인트 제공 | voicekitchen-backend
    |       | type:web | 웹 애플리케이션 | voicekitchen-admin
    |       | type:mobile | 모바일 애플리케이션 | voicekitchen-client
    |       | type:data | 순수 데이터 타입 정의 | libs/models

### 🛠️ 개발 환경 설정 및 실행

1. 전제 조건

    * Node.js (LTS 버전 권장)
    * npm 또는 yarn
    * Flutter SDK (v3.x 이상) 및 관련 환경 변수 설정

2. 의존성 설치
    
    모노레포 루트 디렉토리에서 실행합니다.
    ```bash
    npm install
    # 또는
    yarn install
    ```


3. 환경 변수 설정 (필수)

    백엔드 AI 분석을 위해 .env 파일을 생성하거나, 실행 명령어에 환경 변수를 포함해야 합니다.


4. 프로젝트 실행

    Nx를 사용하여 특정 프로젝트를 실행합니다.
    ```bash
    ⚙️ 백엔드 (NestJS) 실행

    # 개발 모드 실행 (와치 모드)
    npx nx serve voicekitchen-backend
    ```

    ```bash
    💻 관리자 웹 (Next.js) 실행

    # 개발 모드 실행
    npx nx serve voicekitchen-admin
    ```

    ```bash
    📱 모바일 클라이언트 (Flutter) 실행
    특정 장치(시뮬레이터/브라우저)를 지정하여 실행합니다.

    # 웹 브라우저 (Chrome)에서 실행
    npx nx serve voicekitchen-client --configuration=web

    # iOS 시뮬레이터에서 실행
    npx nx serve voicekitchen-client --configuration=ios

    # 안드로이드 에뮬레이터에서 실행
    npx nx serve voicekitchen-client --configuration=android
    ```



# 💡 개발 가이드라인

코드 일관성: 모든 프로젝트는 루트의 .eslintrc.json 규칙을 따릅니다.

의존성 제어: 새로운 라이브러리 참조 시, project.json의 태그 규칙을 위반하지 않도록 주의하십시오. (예: scope:client는 scope:backend를 직접 참조할 수 없습니다