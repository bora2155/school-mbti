# 🏫 나의 학교생활 MBTI

60문항으로 알아보는 나의 학교생활 부캐 MBTI 테스트!

---

## 📁 폴더 구조

```
school-mbti/
├── index.html      ← 메인 앱 (모든 코드가 여기에)
├── vercel.json     ← Vercel 배포 설정
├── .gitignore      ← Git 제외 파일 목록
└── README.md       ← 이 파일
```

---

## 🚀 배포 방법

### 방법 1. Vercel (가장 쉬움 - 추천)

1. [vercel.com](https://vercel.com) 회원가입 (GitHub 계정으로 가능)
2. GitHub에 이 폴더를 올린다 (아래 GitHub 가이드 참고)
3. Vercel 대시보드에서 **"Add New Project"** 클릭
4. GitHub 저장소 선택 → **"Deploy"** 클릭
5. 끝! 자동으로 URL 발급됨

### 방법 2. GitHub Pages (무료)

1. GitHub에 이 폴더를 올린다
2. 저장소 → **Settings** → **Pages**
3. Source: **Deploy from a branch** 선택
4. Branch: **main** / **root** 선택 후 저장
5. `https://유저명.github.io/저장소명` 으로 접속 가능

---

## 📤 GitHub에 올리는 방법

```bash
# 1. 이 폴더에서 Git 초기화
git init

# 2. 파일 전체 추가
git add .

# 3. 첫 커밋
git commit -m "첫 배포: 학교생활 MBTI 테스트"

# 4. GitHub에서 새 저장소 만들고 아래 명령어 실행
git remote add origin https://github.com/유저명/저장소명.git
git branch -M main
git push -u origin main
```

---

## ✨ 앱 기능

- 60문항 MBTI 테스트
- 16가지 학교생활 부캐 결과
- 결과 이미지 저장 (PNG)
- 친구에게 링크 공유
- 모바일 최적화 (375px)
- PWA 지원 (홈 화면에 추가 가능)
