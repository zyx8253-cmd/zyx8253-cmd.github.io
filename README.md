# Hana's Smart Guide — 공식 링크 모음 페이지

YouTube · TikTok · 최신 Shorts를 한 곳에 모은 모바일 우선 링크 페이지입니다.
GitHub Pages에 그대로 올리면 별도 빌드 없이 바로 동작합니다.

## 파일 구성

```
hanas-smart-guide/
├── index.html              # 페이지 전체 (HTML + CSS + 최소 JS, 외부 프레임워크 없음)
├── assets/
│   └── hana-profile.jpg    # 프로필 사진 (600×600 JPG, 약 49KB)
└── README.md               # 이 문서
```

## 연결된 링크 (모두 실제 공개 주소)

| 항목 | 주소 |
|---|---|
| YouTube 채널 | https://www.youtube.com/@hanassmartguide |
| TikTok | https://www.tiktok.com/@quicklifehacks60s |
| Short · Holiday Produce Storage Tips | https://www.youtube.com/shorts/tT2bPOzoTGM |
| Short · Bathroom Cleaning Hacks | https://www.youtube.com/shorts/sNxhig2PyN0 |

## 1분 배포 방법 (GitHub Pages)

1. GitHub에 `zyx8253-cmd` 계정으로 로그인한 뒤 **New repository**를 누릅니다.
2. **Repository name**에 `zyx8253-cmd.github.io`를 그대로 입력하고, 공개 범위는 **Public**으로 둔 뒤 **Create repository**를 누릅니다.
   - 저장소 이름이 `아이디.github.io`이면 주소가 바로 `https://zyx8253-cmd.github.io/`가 되어 설정이 가장 간단합니다.
3. 새 저장소의 **Add file → Upload files**에서 이 폴더 안의 `index.html`과 `assets` 폴더(또는 `assets/hana-profile.jpg`)를 함께 끌어다 놓고 **Commit changes**를 누릅니다.
   - `index.html`이 저장소 맨 위(루트)에, `assets/hana-profile.jpg`가 `assets` 폴더 안에 있어야 합니다.
4. 저장소 상단 **Settings → Pages**로 이동합니다.
5. **Build and deployment**에서 **Source**를 `Deploy from a branch`로, **Branch**를 `main` / `/ (root)`로 고르고 **Save**를 누릅니다.
6. 1~2분 뒤 `https://zyx8253-cmd.github.io/`에 접속해 페이지가 보이면 완료입니다. (모바일에서 열어 확인해 보세요.)

> 다른 저장소 이름(예: `hanas-smart-guide`)을 쓴다면 주소가 `https://zyx8253-cmd.github.io/hanas-smart-guide/`처럼 바뀝니다. 이 경우 `index.html` 안의 `[CANONICAL]` 표시가 붙은 4개 주소(canonical, `og:url`, `og:image`, `twitter:image`, JS의 `FALLBACK_URL`)를 실제 주소로 바꿔 주세요. `og:image`는 카카오톡·페이스북 등 공유 미리보기에 쓰이는 주소입니다.

## 나중에 고칠 때 체크리스트

- **새 Shorts 추가**: `index.html`의 `Featured Shorts` 섹션에서 카드 하나를 복사해 제목·주소(`https://www.youtube.com/shorts/영상ID`)·썸네일 주소(`https://i.ytimg.com/vi/영상ID/oar2.jpg`)만 바꿉니다.
- **틱톡 아이디 변경 (2027-01-18 이후 `@hanassmartguide` 예정)**: TikTok 카드의 `href`와 `@quicklifehacks60s` 표기를 새 아이디로 바꿉니다.
- **제휴 링크**: 실제 정식 링크가 생기면 `index.html` 하단의 `PARTNER / AFFILIATE SECTION — TEMPLATE ONLY` 주석 블록을 풀어 실주소로 채웁니다. 지금은 화면에 보이지 않으며, 깨지는 placeholder 링크는 일부러 넣지 않았습니다.
- **프로필 사진 교체**: 같은 이름의 600×600 JPG로 `assets/hana-profile.jpg`를 덮어쓰면 됩니다.

## 지킨 원칙

- 채널명 `Hana's Smart Guide`, 소개 문구 `Smart, practical everyday tips with Hana ✨ Useful guides that actually help.`만 사용했습니다.
- AI 제작·생성 관련 문구, 특정 주제 나열, 개인정보(본명·이메일·전화번호)는 넣지 않았습니다.
- 외부 라이브러리·빌드 도구 없이 `index.html` 하나로 동작하며, Share 버튼은 링크를 복사해 토스트로 알려 줍니다.
- 외부 요청은 Inter 웹폰트(Google Fonts)와 Shorts 썸네일(YouTube `i.ytimg.com`)뿐입니다. 둘 다 못 불러와도 시스템 글꼴과 노란 그라데이션 배경으로 자연스럽게 대체됩니다.

## 미리보기

`github-pages/hanas-smart-guide-preview.png` — 390×844 모바일 화면 전체 캡처(2배 해상도, 780×2042).
