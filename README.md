# Genome Report 작업환경 설명서

강의실 랩탑(윈도우)과 집 데스크탑에서 **같은 폴더를 이어서** 쓰기 위한 세팅입니다.
필요한 건 딱 세 개의 파일입니다.

| 파일 | 언제 쓰나 | 하는 일 |
|---|---|---|
| `scripts/1_최초설치_...` | 컴퓨터마다 **딱 한 번** | 가상환경 생성 + 패키지 설치 + 깃허브 연결 |
| `scripts/2_작업시작` | 작업 **시작할 때마다** | 깃허브에서 최신본 받기(pull) + Jupyter 실행 |
| `scripts/3_작업저장` | 작업 **끝낼 때마다** | 변경사항 저장 + 깃허브에 올리기(push) |

윈도우는 `.bat`, 맥은 `.command` 파일을 더블클릭하면 됩니다.

---

## 0단계. 준비물 설치 (컴퓨터마다 한 번)

1. **Git** — 윈도우: <https://git-scm.com/download/win> / 맥: 터미널에 `xcode-select --install`
2. **Python** — <https://www.python.org/downloads/>
   - ⚠️ 윈도우 설치 화면 맨 아래 **"Add Python to PATH"** 체크박스 꼭 켜세요.
3. **GitHub 계정** — <https://github.com>

---

## 1단계. 깃허브에 빈 저장소 만들기 (평생 한 번)

1. GitHub 로그인 → 오른쪽 위 **＋** → **New repository**
2. Repository name: `genome-report`
3. **Private** 선택 (과제 파일이니 비공개 권장)
4. 아래 체크박스(README, .gitignore, license)는 **전부 체크 해제**
5. **Create repository** 클릭
6. 나오는 주소를 복사해 둡니다 → `https://github.com/내아이디/genome-report.git`

---

## 2단계. 강의실 랩탑에서 최초 설치

1. 이 `genome-report` 폴더를 원하는 위치에 둡니다. (예: `C:\Users\내이름\Documents\genome-report`)
   - ⚠️ OneDrive/구글드라이브 **안에는 두지 마세요.** 동기화가 서로 충돌합니다.
2. `scripts` 폴더의 **`1_최초설치_윈도우.bat`** 를 더블클릭
3. 검은 창이 뜨고 설치가 진행됩니다. 마지막에 주소를 물어보면 1단계에서 복사한 주소를 **마우스 오른쪽 클릭으로 붙여넣기** 하고 엔터.
4. GitHub 로그인 창이 뜨면 브라우저로 로그인하면 됩니다. (한 번만 하면 이후 기억합니다)

---

## 3단계. 집 데스크탑에서 받아오기

집 컴퓨터에서는 폴더를 복사해 오는 게 아니라 **깃허브에서 내려받습니다.**

1. 바탕화면 등 원하는 위치에서 마우스 오른쪽 클릭 → **Git Bash Here** (맥은 터미널 열고 `cd ~/Documents`)
2. 아래 한 줄을 입력하고 엔터:

```bash
git clone https://github.com/내아이디/genome-report.git
```

3. 생긴 `genome-report` 폴더 안 `scripts` 에서 **`1_최초설치_...`** 를 더블클릭.
   (이미 `.git`이 있으므로 가상환경 설치만 하고 넘어갑니다)

---

## 4단계. 이제부터의 일상 루틴

```
작업 시작  →  2_작업시작  더블클릭  →  Jupyter에서 작업
작업 끝    →  Jupyter 저장(Ctrl+S) → 브라우저 닫기 → 3_작업저장  더블클릭
```

이것만 지키면 강의실에서 하던 작업이 집에서 그대로 열립니다.

> 💡 **제일 중요한 습관:** 자리를 뜨기 전에 항상 `3_작업저장`을 누르세요.
> 저장을 안 하고 집에 가면, 집에서는 어제 상태만 보입니다.

---

## 폴더 구조

```
genome-report/
├── data/raw/          원본 데이터 (받은 그대로, 절대 수정하지 않기)
├── data/processed/    전처리한 데이터
├── notebooks/         주피터 노트북 (.ipynb) 실습 파일
├── src/               반복해서 쓰는 파이썬 함수 (.py)
├── reports/           보고서, 발표자료
├── scripts/           ← 더블클릭하는 파일들
├── requirements.txt   설치할 패키지 목록
└── .gitignore         깃허브에 올리지 않을 것들 목록
```

---

## 자주 겪는 상황

**Q. 새 패키지를 설치했어요 (예: `pip install xgboost`)**
`requirements.txt` 파일을 메모장으로 열어 `xgboost` 한 줄 추가 → 저장 → `3_작업저장`.
다른 컴퓨터에서는 `.venv\Scripts\activate` 후 `pip install -r requirements.txt`.

**Q. `3_작업저장` 했더니 `CONFLICT` 라고 나와요**
양쪽 컴퓨터에서 같은 파일을 고쳤을 때 납니다. Git Bash에서:
```bash
git status          # 충돌난 파일 확인
git checkout --theirs 파일이름   # 깃허브 쪽 버전을 택할 때
git checkout --ours  파일이름   # 내 컴퓨터 버전을 택할 때
git add -A
git rebase --continue
git push
```
헷갈리면 **저장을 거르지 않는 습관**만으로 거의 안 생깁니다.

**Q. 데이터 파일이 100MB가 넘는대요**
깃허브는 파일 하나당 100MB 제한이 있습니다.
`.gitignore` 맨 아래에 `data/raw/파일이름.csv` 를 적어 제외하고, 그 파일은 USB나 구글드라이브로 따로 옮기세요.

**Q. 가상환경이 켜졌는지 어떻게 알아요?**
터미널 맨 앞에 `(.venv)` 가 붙어 있으면 켜진 상태입니다.

---

## 터미널로 직접 하고 싶을 때 (참고)

| 하고 싶은 일 | 명령어 |
|---|---|
| 최신본 받기 | `git pull` |
| 변경사항 전부 담기 | `git add -A` |
| 저장하기 | `git commit -m "설명"` |
| 깃허브에 올리기 | `git push` |
| 현재 상태 보기 | `git status` |
| 가상환경 켜기 (윈도우) | `.venv\Scripts\activate` |
| 가상환경 켜기 (맥) | `source .venv/bin/activate` |
| 가상환경 끄기 | `deactivate` |
