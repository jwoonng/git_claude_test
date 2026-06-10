# PR Convention

## PR 제목 형식

```
<type>(<scope>): <subject>
```

커밋 컨벤션과 동일한 type을 사용합니다. 자세한 내용은 [Commit Convention](Commit_convention.md)을 참고하세요.

**예시**
```
feat(auth): add login feature
fix(README): correct typo
docs(README): update installation guide
```

---

## PR 설명 템플릿

PR 본문은 `.github/PULL_REQUEST_TEMPLATE.md`를 자동으로 사용합니다.

---

## 작성 규칙

1. 제목은 50자 이내로 작성
2. 제목 끝에 마침표(`.`) 금지
3. 제목은 영문 명령형으로 작성
4. 하나의 PR에는 하나의 목적만 포함
5. 리뷰어를 최소 1명 이상 지정

---

## PR 머지 전 체크리스트

- [ ] 제목이 컨벤션을 따르는가
- [ ] 변경 사항이 명확히 설명되어 있는가
- [ ] 관련 이슈가 연결되어 있는가
- [ ] 테스트가 통과했는가
