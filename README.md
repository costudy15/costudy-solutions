# 코스터디 비주얼 풀이 (solutions.costudy.co.kr)

수업 문제의 인터랙티브 비주얼 풀이를 모아두는 정적 사이트입니다.
빌드 과정이 없어서 파일만 올리면 그대로 배포됩니다.

## 폴더 구조

```
index.html   ← 풀이 목록 페이지 (맨 아래 SOLUTIONS 배열에 한 줄씩 추가)
p/           ← 풀이 HTML 파일을 넣는 폴더 (/p/파일명.html 로 서빙)
```

## 최초 설정 (한 번만)

1. **GitHub 저장소 만들기** — github.com에서 New repository → 이름 예: `costudy-solutions` → 이 폴더의 파일 전부 업로드(Add file → Upload files)
2. **Vercel 연결** — vercel.com → Add New → Project → 방금 만든 저장소 Import → Framework Preset은 **Other** 그대로 → Deploy
3. **서브도메인 연결**
   - Vercel 프로젝트 → Settings → Domains → `solutions.costudy.co.kr` 추가
   - costudy.co.kr 도메인을 관리하는 곳(DNS)에서 레코드 추가:
     `CNAME | solutions | cname.vercel-dns.com`
   - 몇 분 뒤 https://solutions.costudy.co.kr 접속 확인
4. **본체 사이트에 메뉴 달기 (선택)** — costudy-schedule 저장소의 `app/page.jsx` NAV 배열에 한 줄 추가:
   ```js
   ['비주얼 풀이', 'https://solutions.costudy.co.kr'],
   ```

## 풀이 추가하는 방법 (평소, 2단계)

1. 풀이 HTML 파일을 `p/` 폴더에 업로드
2. `index.html` 맨 아래 `SOLUTIONS` 배열에 한 줄 추가:
   ```js
   { lesson: "2026 여름특강 1강", title: "이차함수 최대·최소", file: "summer1-p1.html", date: "2026-07" },
   ```
커밋하면 Vercel이 자동으로 배포합니다 (1분 내외).

## PPT QR 주소 형식

```
https://solutions.costudy.co.kr/p/파일명.html
```

## 참고

- 정적 HTML만 있어서 **빌드 실패로 배포가 막히는 일이 없습니다.**
- 첫 배포 확인 후 `index.html`의 샘플 줄과 `p/sample.html`은 지워도 됩니다.
