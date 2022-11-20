## Requirements
- `pip install jupyter-book` (https://jupyterbook.org/en/stable/intro.html)
- `pip install ghp-import` (https://pypi.org/project/ghp-import)

## 기본 정보 수정
- `_config.yml`에서 수정 가능
  - title : gitbook 제목 (왼쪽 상단 로고 하단)
  - repository - url : 해당 repo url

## 페이지 추가
- `book/docs/` 에 `.md` 또는 `.ipynb` 파일 추가
- `_toc.yml`에서 목차 수정
  - file : 파일명
  - section : 하위 목차
- `jupyter-book build book`
- git add - commit - push 진행
- `ghp-import -n -p -f book/_build/html -m "[commit 메시지]"` : gh-pages 브랜치에 자동 commit됨