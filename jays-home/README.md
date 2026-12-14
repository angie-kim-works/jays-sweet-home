# Jay's Home sweet home

집 관리 기록 웹앱. 빌드 과정이 없는 정적 사이트라서 이 폴더를 그대로 Vercel에 올리면 됩니다.
기록은 서버가 아니라 **브라우저(아이폰) 안에 저장**됩니다.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| index.html | 앱 전체 (화면 + 기능) |
| manifest.webmanifest | 홈 화면 앱 설정 (이름, 색, 아이콘) |
| apple-touch-icon.png | 아이폰 홈 화면 아이콘 (픽셀 집) |
| icon-192.png, icon-512.png | 그 밖의 기기용 아이콘 |

## 배포 방법 A — GitHub + Vercel (추천)

1. GitHub에 새 저장소를 만든다 (예: `jays-home`, Private로 해도 됨).
2. 이 폴더의 파일들을 저장소 맨 위에 올린다.
   - 웹에서 할 때: 저장소 → Add file → Upload files → 파일 전부 끌어다 놓기 → Commit
3. https://vercel.com → Add New… → Project → 방금 만든 저장소를 Import
4. 설정 화면에서 Framework Preset은 **Other**로 두고, Build Command와 Output Directory는 비워 둔 채 **Deploy**를 누른다.
5. 1분쯤 뒤에 `https://jays-home-xxxx.vercel.app` 같은 주소가 나온다.

이후 파일을 고쳐서 GitHub에 올리면 Vercel이 자동으로 다시 배포한다.

## 배포 방법 B — Vercel CLI

```bash
npm i -g vercel
cd jays-home
vercel          # 처음 한 번은 로그인과 프로젝트 설정 질문에 답하기 (기본값 Enter)
vercel --prod   # 실제 주소로 배포
```

## 아이폰 홈 화면에 추가

1. 아이폰 **Safari**에서 배포된 주소를 연다.
2. 공유 버튼(네모 + 위쪽 화살표) → **홈 화면에 추가** → 추가
3. 픽셀 집 아이콘이 생긴다. 아이콘으로 열면 주소창 없이 앱처럼 뜬다.

> 기록은 "홈 화면 아이콘으로 연 앱"에 저장된다. Safari 탭에서 연 같은 주소와는 저장 공간이 따로라서,
> 앞으로는 꼭 **홈 화면 아이콘으로만** 열어서 쓰는 걸 추천.

## 백업

- 기록 내역 탭 아래에 **백업 내보내기 / 백업 불러오기**가 있다.
- 내보내기를 누르면 공유 시트가 뜬다 → "파일에 저장"으로 iCloud Drive에 보관.
- 폰을 바꾸거나 데이터가 지워졌을 때는 새 폰에서 앱을 홈 화면에 추가한 다음, 불러오기로 그 파일을 고르면 된다. (지금 있는 기록을 통째로 바꿈)

## 참고

- 주소는 누구나 열 수 있지만, 기록은 각자의 기기에만 저장되기 때문에 다른 사람에게 내 기록이 보이지 않는다.
- 글꼴(Pretendard, 갈무리)은 jsDelivr CDN에서 불러온다. 인터넷이 없을 때는 기본 글꼴로 보인다.
