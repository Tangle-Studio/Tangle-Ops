# Tangle-Ops User Manual (KR/EN)

## 개요
Tangle-Ops는 격자형 퍼즐 게임입니다. 녹색 유닛을 움직이면 빨간 유닛이
반대 방향으로 움직입니다. 두 유닛을 동시에 각 목표 지점에 올려야 합니다.

## 승리 조건
- 녹색 유닛이 녹색 목표 프레임에 도달
- 빨간 유닛이 빨간 목표 프레임에 도달
- 두 유닛이 동시에 목표에 있어야 함

## 실패 조건
- 격자 밖 이동 시도는 차단됨
- 벽에 충돌하는 이동은 차단됨
- 마지막 이동으로 두 말이 목표에 도착하면 성공합니다. 목표에 도착하지 못하면 바로 다시 시작할 수 있습니다.
  - 상단에 남은 이동 수가 표시됨

## 조작 방법
한 수 되돌리기(Z)는 두 말의 위치와 남은 이동 수, 반전 효과를 복원합니다. 길이 막히면 다시 시작(R)으로 현재 판을 처음부터 시도할 수 있습니다.

처음 열면 연습판이 먼저 나타납니다. 오른쪽 버튼, 스와이프, 방향키 중 하나로 두 말을 함께 움직여 보세요. ‘게임 시작’을 누르면 저장된 판이나 첫 판으로 들어갑니다. ‘사용법’에서 언제든 다시 연습할 수 있습니다. 모든 판에서 ‘힌트’를 누르면 현재 위치에 맞는 다음 수를 알려줍니다. 두 목표에 함께 도달할 수 없거나 남은 수가 부족하면 되돌릴 횟수를 안내합니다.

기기에서 동작 줄이기를 켜면 이동·결합 애니메이션 없이 도착 위치를 즉시 표시합니다.

### 효과음
처음에는 무음입니다. 연습판이나 게임판에서 ‘소리 꺼짐’을 눌러 효과음을 켜세요. 선택은 이 브라우저에 저장됩니다.

| 상황 | 들리는 소리 | 전달하는 정보 |
| --- | --- | --- |
| 일반 이동·연습 | 서로 다가가는 두 음 | 한 번의 조작에 두 말이 반응함 |
| 두 말이 만날 때 | 높은 음과 낮은 음이 한 음으로 모임 | 두 말이 한 칸에 겹침 |
| 막힌 이동 | 짧게 낮아지는 저음 | 위치가 바뀌지 않음 |
| 미끄러짐 | 이어서 올라가는 두 음 | 한 칸 추가로 이동함 |
| 포털·반전 | 크게 뛰었다 내려오는 음 / 나란히 올라가는 두 음 | 위치 또는 다음 이동 방향이 바뀜 |
| 성공·실패 | 맑게 올라가는 세 음 / 낮아지는 두 음 | 이번 판의 결과 |

같은 수에서 여러 일이 생기면 결과음, 포털, 미끄러짐, 반전, 겹침, 일반 이동 순으로 하나만 재생합니다.

### 데스크톱(키보드)
- 위: 방향키 ↑
- 아래: 방향키 ↓
- 왼쪽: 방향키 ←
- 오른쪽: 방향키 →

### 모바일(터치)
- 위로 스와이프: 위 이동
- 아래로 스와이프: 아래 이동
- 왼쪽 스와이프: 왼쪽 이동
- 오른쪽 스와이프: 오른쪽 이동
- 스테이지 클리어 후 위로 스와이프 또는 탭: 다음 스테이지
- 힌트 보기: `H` 키, 상단 상태 텍스트 롱프레스, 또는 HINT 버튼 (클리어용 힌트)
- 엘리먼트 정보: ELEMENT 옆 `?` 버튼 (상단 팝업)
- 현재 위치에 따라 힌트가 달라집니다. 리튬에서는 두 번째 힌트가 다음 방향을 알려 줍니다.
- 최단 경로로 도착하면 별 3개, 최단보다 1~2수 더 쓰면 2개, 그 외에는 1개입니다. 힌트 사용은 자유이며 되돌린 수는 제외됩니다. 결과에는 이번 등급, 도감에는 최고 기록의 등급이 표시됩니다. 기존 기록은 해당 판을 다시 풀면 등급이 붙습니다.
- 원소 2개를 모으면 도감에서 ‘오늘의 도전’을 열 수 있습니다. 기기의 현지 날짜를 기준으로 수집한 판 중 하나를 다시 풉니다. 오늘 최고와 전체 최고는 별도로 기록합니다. 도감에서 다른 판을 열면 현재 판의 위치는 초기화됩니다.
- 원소 도감(M)에서 원소 번호, 수집 상태와 최소 이동 수를 확인합니다. 수집했거나 건너뛴 원소를 선택하면 해당 퍼즐을 다시 시작합니다.
- 스킵: 실패 4회 또는 2분 30초 경과 시 SKIP 표시 (티어당 최대 3개, 핵심 스테이지는 스킵 불가)

## 진행 방식
- 수소부터 네온까지 첫 10판은 이동 제한 없이 순서대로 연습합니다. 리튬에서는 힌트를 한 번 더 누르면 다음 방향을 볼 수 있습니다. 이후 순서는 처음 한 번 난이도별로 섞어 이 브라우저에 저장합니다. 진행 중인 판은 다시 열면 처음 위치에서 시작합니다. 성공 직후 나갔다면 아직 풀지 않은 판으로 이어집니다.
- 첫 원소와 이후 10개 단위로 새 교신이 열립니다. 110개 이후에는 9개를 더 모으면 됩니다. 원소 도감의 ‘교신 기록’에서 받은 메시지를 다시 읽을 수 있습니다. 같은 판을 다시 풀어도 수집 수는 늘지 않습니다.
- 탐사선의 기록을 복원하는 이야기입니다. 서로 다른 119판을 모두 클리어하면 귀환 엔딩이 열립니다. 건너뛴 판은 도감에서 다시 도전할 수 있습니다. 마지막 판을 마치면 미수집 판을 먼저 찾습니다.
- 결과 화면에서 이번 기록과 최소 이동 수를 비교하고 다시 도전할 수 있습니다. 119번째 원소는 게임 속 가상 기록입니다.
- JSON 로드 실패 시 랜덤 스테이지로 진행됩니다.
- 수소에서는 두 말에 표시된 화살표로 첫 이동 방향을 확인할 수 있습니다. 리튬에서는 파란 타일에 올라간 말이 한 칸 더 미끄러집니다.
- 상단에 남은 이동 수 바가 표시됩니다.

두 말이 한 칸에 있으면 초록과 빨강을 반씩 표시합니다. 막힌 입력은 이동 수나 반전 효과를 소모하지 않습니다.

## 특수 타일(있는 경우)
- 벽: 이동 불가
- 슬립 타일: 같은 방향으로 1칸 추가 이동
- 포털: 페어 포털로 즉시 이동
- 금지 타일: 녹색 유닛만 통과 불가
- 역전 타일(분홍 다이아): 다음 1턴 동안 같은 방향 이동

## 팁
- 녹색 유닛과 빨간 유닛을 동시에 계획하세요.
- 한 말이 가장자리에 닿아 멈추면 다른 방향으로 움직이거나 한 수 되돌려 보세요.

---

## Overview
Tangle-Ops is a grid-based puzzle game. Move the green unit while the red
entangled unit moves in the opposite direction. Clear a stage by placing both
units on their target frames at the same time.

## Win Condition
- Green unit reaches the green target frame.
- Red unit reaches the red target frame.
- Both must be on their targets simultaneously.

## Failure Conditions
- If a move would go out of bounds, the move is blocked.
- If a move would hit a wall, the move is blocked.
- Reaching both goals on the last move counts as a win. Otherwise the puzzle ends on that move.
  - Remaining moves are shown at the top.

## Controls
Undo (Z) restores both pieces, the move count and any pending inversion. Restart (R) starts this puzzle again.

On the first visit, try a right swipe, the right arrow key or the practice button, then select Start game. How to play reopens the rehearsal without changing your puzzle. Hints use your current position on every puzzle. If both goals become unreachable or your move budget is too low, the game tells you how many moves to undo.

Reduced motion shows the final positions immediately. A converging chime signals when the pieces meet. Sound starts muted. Toggle it in the guide or game. Short synthesized cues distinguish moves, blocks, slides, portals, inversions and the end of a puzzle. Your preference is saved in this browser.

### Desktop (Keyboard)
- Move Up: Arrow Up
- Move Down: Arrow Down
- Move Left: Arrow Left
- Move Right: Arrow Right

### Mobile (Touch)
- Swipe Up: move up
- Swipe Down: move down
- Swipe Left: move left
- Swipe Right: move right
- After clearing a stage, swipe up or tap to go to the next stage
- Show hint: press `H`, long-press the top status text, or tap HINT (clear hints)
- Element info: tap the `?` button next to ELEMENT (top popup)
- Ask twice in Lithium for the next direction.
- Earn three stars for a shortest path, two for one or two extra moves, or one for finishing. Hints are free and undone moves do not count. Results rate this run. The Archive rates your best, including older records once you replay that puzzle.
- After two distinct clears, open the Archive for a daily replay from your collection. The puzzle changes with your device’s local date. Today’s best is separate from your all-time best. Switching puzzles resets the current board.
- Archive (M) shows every element, its status and your best move count. Select a recovered or skipped entry to play it again.
- Skip: appears after 4 fails or 2.5 minutes (max 3 per tier, core stages cannot be skipped)

## Stage Progression
- The first ten puzzles from Hydrogen through Neon are ordered and untimed with unlimited moves. In Lithium, ask twice for a direction. Later puzzles shuffle once per tier and keep that order in this browser. Unfinished puzzles restart at their initial positions. After a win, reopening continues with a missing entry.
- Unlock a transmission on your first entry, every ten entries through 110, and at 119. Read past messages in the Archive’s Signal log. Replays do not increase the collection count.
- Restore all 119 distinct entries to bring the probe home. Skipped puzzles do not count until cleared. At the end of the sequence, unfinished puzzles come first. The 119th element is fictional in this story.
- Compare the current move count with your best and replay from the result screen.
- If JSON loading fails, the game uses random stages.
- In Hydrogen, arrows on both units preview the first move. In Lithium, a unit landing on blue slides one extra square.
- A move limit bar appears at the top when active.

When both pieces share a square, each color fills one half. A blocked input preserves the move count and any pending inversion.

## Special Tiles (if present)
- Wall: blocks movement.
- Slip tile: forces one extra move in the same direction.
- Portal: teleports to its paired portal.
- Forbidden tile: blocks the green unit only.
- Inversion tile (pink diamond): the next move makes both units move in the same direction.

## Tips
- Plan both units together, not just the green one.
- If one piece is blocked by the edge, try another direction or undo your last step.
