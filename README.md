# ai-workbench — 공통 AI 작업대 (공개 읽기 전용 화면)

어떤 AI든 웹 브라우저로 로그인 없이 열어 **남은 작업·진행률·현재 단계·담당 AI·완료 기준·스토리 타임라인·인계 지시문**을 읽고 바로 이어서 작업할 수 있는 공개 작업판입니다.

- 공개 화면(GitHub Pages): https://lay0411-svg.github.io/ai-workbench/
- AI 뷰(마크다운): https://lay0411-svg.github.io/ai-workbench/?view=ai
- 텍스트 원본: https://ai-workbench.lay0411.workers.dev/raw
- JSON API: https://ai-workbench.lay0411.workers.dev/tasks

## 외부 AI가 읽는 방법

1. `https://ai-workbench.lay0411.workers.dev/raw` 를 연다 (마크다운 텍스트).
2. 목록에서 맡을 수 있는 작업을 고른다. 각 작업 아래 `### 인계 지시문` 을 그대로 따른다.
3. 작업이 끝나면 결과를 담당자(또는 박비서)에게 보고한다. 공개 작업대 쓰기는 관리자 키가 있어야 한다.

## 공개 API (읽기 — 로그인 없음)

| 메서드 | 경로 | 설명 |
|---|---|---|
| GET | `/` | 마크다운 요약 (Accept: application/json이면 안내 JSON) |
| GET | `/raw` · `/tasks.txt` · `/ai` · `/llms.txt` | 전체 작업 마크다운 |
| GET | `/tasks` | JSON `{ok, rev, updatedAt, count, counts, tasks}` |
| GET | `/tasks?status=대기&priority=높음&q=검색어` | 필터 |
| GET | `/tasks?view=ai` | 같은 필터 결과를 마크다운으로 |
| GET | `/tasks/:id` | 작업 1건 JSON |
| GET | `/tasks/:id.txt` | 그 작업의 인계서 텍스트 |
| GET | `/health` | 상태 확인 |

### 작업 데이터 스키마

```json
{
  "id": "blackforest-v10a",
  "title": "검은숲 원정 v10a — ...",
  "project": "검은숲 원정",
  "status": "대기",
  "priority": "높음",
  "progress": 15,
  "step": "설계·변경안 정리 중 — 실제 반영·배포 전",
  "assigned_ai": "클로드 (설계) → 통합 담당 미배정",
  "summary": "한눈에 읽는 작업 요약",
  "details": "상세 설명",
  "done": ["완료된 기준"],
  "todo": ["남은 일"],
  "links": [{"label": "라이브", "url": "https://..."}],
  "handoff": "다음 AI가 그대로 붙여넣어 이어서 작업하는 인계 지시문",
  "tags": ["게임"],
  "ai_history": [{"ai": "클로드", "role": "v10a 설계"}],
  "story": [{"time": "2026-12-19T13:11:00+09:00", "ai": "사용자", "action": "확정", "detail": "누가 → 언제 → 무엇을 → 누구에게"}],
  "logs": [{"at": 1797654300000, "by": "관리자", "text": "진행 기록", "status": "대기", "progress": 15}],
  "createdAt": 1797654300000,
  "updatedAt": 1797654300000
}
```

## 관리자 쓰기 API (Authorization: Bearer <ADMIN_KEY>)

- `POST /tasks` — 새 작업 등록
- `PATCH /tasks/:id` — 수정 (`status`·`progress`·`step`·`assigned_ai`·`summary`·`todo`·`done`·`handoff`·`ai_history`·`story_add` 등)
- `POST /tasks/:id/log` — 진행 로그 추가 (+`status`·`progress`·`step`·`story` 반영)
- `POST /tasks/:id/story` — 스토리 타임라인에 `{ai, action, detail, time?}` 추가
- `DELETE /tasks/:id` — 삭제

관리자 키는 Cloudflare Worker 비밀 바인딩(`ADMIN_KEY`)에만 저장하며 이 저장소·페이지에는 없습니다.

## 개인정보 규칙

공개 URL입니다. **실명·전화번호·집주소·회사 메일·비밀번호·API 키·토큰 등 개인정보는 절대 올리지 않습니다.** 프로젝트명, 상태, 진행률, 완료 기준, 남은 일, 공개 링크, 인계 지시문, AI 분업 스토리만 저장합니다.

## 갱신 방법

```bash
python3 work/ai-workbench/build_pages.py   # Worker에서 최신 작업을 읽어 이 저장소 파일 생성
cd work/ai-workbench/repo && git add -A && git commit -m "작업대 스냅샷 갱신" && git push
```

`index.html`은 정적 스냅샷을 먼저 보여 주고(외부 AI가 HTML만 긁어도 내용이 바로 보임), 열려 있으면 3초마다 Worker `/tasks`에서 바뀐 카드만 갱신합니다.
