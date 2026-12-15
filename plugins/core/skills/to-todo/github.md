# GitHub PR 수집 규칙

`to-todo` 수집의 GitHub 부분입니다. `gh` CLI로 내가 움직여야 하는 PR을 찾아 오늘 Daily 노트의 `# TODO`를 최신으로 맞춥니다.
GitHub은 읽기만 하고 리뷰·머지·코멘트를 하지 않습니다. `gh`가 없거나 로그인되지 않았으면 이 출처를 건너뜁니다.

## 조회

GraphQL 한 번으로 세 가지를 같이 읽습니다. PR마다 `gh pr view`를 부르지 않습니다.

- `review`: 내 리뷰가 요청된 열린 PR
- `mine`: 내가 올린 열린 PR
- `p0`, `p1`, …: 노트 `# TODO`의 `[ ]` 항목에 이미 있는 PR 링크마다 하나씩. 닫히거나 머지된 PR은 검색에 나오지 않으므로 URL로 따로 읽습니다

```bash
gh api graphql -f query='
fragment F on PullRequest { url title isDraft state updatedAt author { login } reviewDecision mergeable
  commits(last: 1) { nodes { commit { statusCheckRollup { state } } } } }
query {
  review: search(query: "is:pr is:open archived:false review-requested:@me {UPDATED}", type: ISSUE, first: 30) { nodes { ...F } }
  mine: search(query: "is:pr is:open archived:false author:@me {UPDATED}", type: ISSUE, first: 30) { nodes { ...F } }
  p0: resource(url: "{노트의 PR URL}") { ...F }
}' --jq '[.data | to_entries[] | .key as $k | (.value.nodes // [.value])[] | select(. != null)
  | {src: $k, url, title, isDraft, state, updatedAt, author: .author.login, reviewDecision, mergeable,
     ci: .commits.nodes[0].commit.statusCheckRollup.state}]'
```

- `{UPDATED}`: `last_run.github`가 있으면 `updated:>={last_run.github}`(ISO 시각)을 넣어 그 뒤 바뀐 PR만 받습니다. 없으면 비웁니다.
- 노트에 PR 링크가 없으면 `p0` 줄을 뺍니다.

## 할 일로 보는 PR

| 출처 | 조건 | 할 일 |
| --- | --- | --- |
| `review` | 초안이 아님, 사람이 올림 | `{작성자} PR 리뷰` |
| `mine` | `ci`가 `FAILURE`·`ERROR` | `CI 실패 고치기` |
| `mine` | `mergeable`이 `CONFLICTING` | `충돌 해결` |
| `mine` | `reviewDecision`이 `CHANGES_REQUESTED` | `리뷰 반영` |
| `mine` | `reviewDecision`이 `APPROVED`이고 `ci`가 `SUCCESS` | `머지` |

- 위에 없는 내 PR(리뷰 대기, CI 진행 중, 초안)은 다른 사람이나 CI를 기다리는 상태라 새로 넣지 않습니다. 노트에 이미 있으면 상태만 고칩니다.
- 봇(`dependabot`, `renovate` 등 `[bot]`·봇 계정)이 올린 리뷰 요청과 30일 넘게 갱신되지 않은 PR은 넣지 않고 건수만 보고합니다.

## 노트와 맞추기

짝짓기는 PR URL로 합니다. 본문 3단계의 규칙(체크 상태, 상태 표시, 링크만 고침)을 그대로 따릅니다.

| PR 상태 | 노트 처리 |
| --- | --- |
| `MERGED`·`CLOSED` | `[x]`로 체크하고 상태 표시를 지웁니다 |
| 열림 | 요약 뒤 상태 표시를 위 표의 할 일이나 `(리뷰 대기)`·`(CI 진행 중)`으로 바꾸거나 붙입니다 |

새 항목 형식입니다.

```md
- [ ] {할 일}: {PR 제목 요약} — [{저장소}#{번호}]({PR URL})
```

- PR 제목에 Jira 키(`SEARCH-15556` 등)가 있고 그 키의 항목이 TODO에 있으면 그 항목 아래에 한 단계 들여써서 넣습니다.
- 같은 PR이 `review`와 `mine`에 모두 나오면 `mine`으로 봅니다.

## 완료 보고

`to-todo` 완료 보고에 아래를 더합니다.

- 넣지 않은 PR을 이유별 건수로 적습니다(이미 있음, 기다리는 중, 봇, 오래됨).
- 내 PR 중 승인되고 CI가 통과해 머지만 남은 것을 먼저 알립니다.
