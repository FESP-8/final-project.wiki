<br>

# 1. Commit 메시지 구조 😆
```
type : 수정 및 변경사항 간단히 적기 #이슈번호
```

- type: 어떤 의도로 커밋했는지를 type에 명시
- body: 긴 설명이 필요한 경우에 작성. 최대 75자를 넘기지 않기. 어떻게가 아닌 무엇을 왜 했는지를 작성.
- footer: * issue tracker ID를 명시합니다.

## 예시
```
ex)
🚚 remove: 이미지 삭제 #13
🌱 chore: 이미지 assets 수정 및 추가 #11

```

<br>

<br>

# 2. Commit Type 🐯🐯

Type | 설명
-- | --
✨ Feat | 기능 추가, 삭제, 변경
🐛 Fix | 버그, 오류 수정
♻️ Refactor | 테스트 코드 추가, 삭제, 변경 등 
🧪 Test | 테스트 코드 추가, 삭제, 변경 등
🎨 Style | CSS 등 사용자 UI 디자인 변경 (제품 코드 수정 발생)
💬 Comment | 필요한 주석 추가 및 변경
📝 Docs | readme.md, json 파일 등 수정 (문서 관련, 코드 수정 없음)
🚚 Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
🚚 Remove | 파일을 삭제하는 작업만 수행한 경우
⚙️ Config | npm 모듈 설치, 패키지 매니저 설정할 경우, etc 등 (ex. gitignore)

<br>

