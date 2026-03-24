```bash
git clone [저장소 URL]
cd wm-811k

# 가상환경 생성
uv venv

# 가상환경 활성화 (Windows Bash 기준)
. .venv/Scripts/activate

# 필수 라이브러리 설치
uv pip install -r requirements.txt

(kaggle wafer map WM-811K dataset)
https://www.kaggle.com/datasets/qingyi/wm811k-wafer-map?select=LSWMD.pkl 

1. 프로젝트 루트 디렉토리에 data 폴더를 생성.

2. 공유된 경로에서 LSWMD.pkl 파일을 다운로드.

3. 다운로드한 파일을 data/ 폴더 내부에 배치.