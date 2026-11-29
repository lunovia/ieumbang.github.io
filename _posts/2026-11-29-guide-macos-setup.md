---
title: "macOS에서 Flask와 Pyrebase4를 활용한 EwhaMarket 개발 환경 구축 가이드"
date: 2026-11-29
---

# macOS에서 Flask와 Pyrebase4를 활용한 EwhaMarket 개발 환경 구축 가이드

**Category:** Guide

## 1. 개발 배경 (Context)

우리 팀은 Flask와 Firebase Realtime Database를 활용하여 이화여자대학교 학생들을 위한 중고 거래 웹 서비스인 EwhaMarket을 개발하였다. 사용자는 상품을 등록하고, 등록된 상품의 상세 정보를 확인하거나 후기를 작성할 수 있다.

이번 글에서는 macOS에서 EwhaMarket 프로젝트의 개발 환경을 설정하고 실행하는 과정을 단계별로 정리하고자 한다.

## 2. 개발 환경 및 프로젝트 구조

EwhaMarket 프로젝트는 다음과 같은 기술을 기반으로 구성되어 있다.

- OS: macOS
- Programming Language: Python
- Web Framework: Flask
- Database: Firebase Realtime Database
- Firebase Library: Pyrebase4
- IDE: Visual Studio Code
- Version Control: Git 및 GitHub

프로젝트는 다음과 같은 구조로 구성되어 있다.

```text
EwhaMarket/
├── app.py
├── database.py
├── requirements.txt
├── templates/
└── static/
```

각 파일과 폴더의 역할은 다음과 같다.

- `app.py`: Flask 서버 실행 및 사용자 요청 처리
- `database.py`: Firebase 연결 및 데이터 저장·조회
- `requirements.txt`: 프로젝트에 필요한 Python 라이브러리 관리
- `templates/`: 상품 목록, 상품 상세, 로그인 등의 HTML 파일 관리
- `static/`: CSS 및 이미지 등의 정적 파일 관리

위 파일들은 EwhaMarket을 로컬 환경에서 실행하는 데 필요한 주요 구성 요소이다.

![EwhaMarket 프로젝트 구조](../assets/ewhamarket-structure.png)

## 3. Python 가상환경 설정

### 3-1. Python 설치 확인

먼저 터미널에서 Python이 정상적으로 설치되어 있는지 확인한다.

```bash
python3 --version
```

Python 버전이 출력되면 프로젝트의 디렉터리로 이동하여 가상환경을 생성한다.

### 3-2. 가상환경 생성 및 활성화

```bash
python3 -m venv .guide-venv
source .guide-venv/bin/activate
```

가상환경을 사용하면 프로젝트에 필요한 라이브러리를 다른 Python 프로젝트와 분리하여 관리할 수 있다.

macOS에서는 `source` 명령어를 사용하여 가상환경을 활성화한다. 터미널 앞에 가상환경 이름이 표시되면 활성화가 완료된 것이다.

현재 사용하고 있는 Python의 경로는 다음 명령어로 확인할 수 있다.

```bash
which python
```

![macOS Python 가상환경 활성화](../assets/macos-venv.png)

## 4. Flask 및 Pyrebase4 설치

EwhaMarket 프로젝트에는 필요한 라이브러리가 `requirements.txt` 파일에 정리되어 있다.

```bash
python -m pip install -r requirements.txt
```

Flask는 웹 서버를 실행하고 HTTP 요청을 처리하기 위해 사용된다. Pyrebase4는 Python 코드에서 Firebase의 기능을 사용할 수 있도록 도와주는 라이브러리이다.

설치가 완료된 후에는 다음 명령어를 통해 두 라이브러리를 정상적으로 사용할 수 있는지 확인한다.

```bash
python -c "import flask, pyrebase; print('Flask and Pyrebase imported successfully')"
```

처음 프로젝트를 실행할 때 Pyrebase 모듈을 찾을 수 없다는 오류가 발생하였다. 이 과정을 통해 라이브러리를 설치하는 것뿐만 아니라 현재 어떤 Python 환경을 사용하고 있는지 확인하는 것도 중요하다는 것을 알게 되었다.

![Flask 및 Pyrebase4 설치 과정](../assets/pyrebase-install.png)

## 5. Firebase 연결 설정

EwhaMarket에서는 Firebase Realtime Database를 사용하여 상품과 사용자 등의 데이터를 관리한다.

기존 프로젝트의 `database.py`에는 Firebase 연결을 담당하는 `DBhandler` 클래스가 구현되어 있다.

```python
from database import DBhandler

DB = DBhandler()
```

이 클래스는 Firebase 설정 정보를 읽어 데이터베이스와 연결한다.

프로젝트를 실행하기 위해서는 다음 경로에 팀에서 사용하는 Firebase 설정 파일이 필요하다.

```text
authentication/firebase_auth.json
```

처음에는 해당 파일이 없어 프로젝트를 정상적으로 실행할 수 없었다. 설정 파일을 준비한 이후에도 필요한 설정 항목이 올바르게 작성되어 있는지 확인하는 과정이 필요했다.

Firebase 설정 파일은 팀에서 정한 방법에 따라 전달받아야 하며, 비밀번호나 서비스 계정 키 등 민감한 정보가 포함된 파일을 공개 GitHub 저장소에 올리지 않도록 주의해야 한다.

## 6. Flask 서버 실행 및 결과 확인

모든 개발 환경 설정이 완료되면 다음 명령어를 실행한다.

```bash
python app.py
```

서버가 정상적으로 실행되면 터미널에서 로컬 서버 주소를 확인할 수 있다.

```text
Running on http://127.0.0.1:5000
```

![Flask 서버 실행 결과](../assets/flask-running.png)

브라우저에서 해당 주소에 접속하면 EwhaMarket의 웹 페이지를 확인할 수 있다.

상품 목록 페이지에서는 Firebase에 저장된 상품 정보를 조회할 수 있으며, 상품을 선택하면 해당 상품의 상세 페이지로 이동할 수 있다.

![EwhaMarket 웹 페이지 실행 결과](../assets/ewhamarket-result.png)

## 7. 배운 점 (What I Learned)

이번 프로젝트를 진행하면서 웹 개발에서는 기능을 구현하는 것뿐만 아니라 개발 환경을 올바르게 설정하는 것도 중요하다는 것을 배웠다.

처음에는 팀원들이 작성한 코드를 그대로 실행하면 웹 페이지를 바로 확인할 수 있을 것이라고 생각했다. 하지만 실제로는 Python 패키지 설치, 가상환경 설정, Firebase 연결 등 여러 준비 과정이 필요하였다.


이번에 정리한 가이드를 통해 macOS를 사용하는 다른 팀원들도 EwhaMarket의 개발 환경을 보다 쉽게 설정할 수 있기를 기대한다.

## 8. 참고 자료 (References)

- [Flask Documentation](https://flask.palletsprojects.com/)
- [Python Virtual Environments](https://docs.python.org/3/library/venv.html)
- [Firebase Realtime Database](https://firebase.google.com/docs/database)
- [Pyrebase4](https://github.com/nhorvath/Pyrebase4)
- [EwhaMarket GitHub Repository](https://github.com/lunovia/2026_osp_project_-)
