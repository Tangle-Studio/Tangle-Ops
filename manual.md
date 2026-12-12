# Tangle-Ops User Manual (KR/EN)

## 개요
Tangle-Ops는 격자형 퍼즐 게임입니다. 녹색 유닛을 움직이면 빨간 유닛이
반대 방향으로 움직입니다. 두 유닛을 동시에 각 목표 지점에 올려야 합니다.

## 승리 조건
초록 원은 둥근 테두리에, 빨간 네모는 네모난 테두리에 동시에 들어가야 합니다. 두 말을 잇는 점선은 서로 연결되어 있다는 표시입니다. 점선을 따라 이동할 필요는 없습니다.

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
- 원소 이름 옆 `?` 버튼을 누르면 안내 영역에 원소 정보가 나타납니다.
- 현재 위치에 따라 힌트가 달라집니다. 리튬에서는 첫 힌트를 읽고 같은 자리의 ‘방향 보기’를 누르면 다음 수를 화살표로 볼 수 있습니다.
- 최단 경로로 도착하면 별 3개, 최단보다 1~2수 더 쓰면 2개, 그 외에는 1개입니다. 힌트 사용은 자유이며 되돌린 수는 제외됩니다. 결과에는 이번 등급, 도감에는 최고 기록의 등급이 표시됩니다. 기존 기록은 해당 판을 다시 풀면 등급이 붙습니다.
- 원소 2개를 모으면 도감에서 ‘오늘의 도전’을 열 수 있습니다. 기기의 현지 날짜를 기준으로 수집한 판 중 하나를 다시 풉니다. 오늘 최고와 전체 최고는 별도로 기록합니다. 도감에서 다른 판을 열면 현재 판의 위치는 초기화됩니다.
- 원소 도감(M)에서 원소 번호, 수집 상태와 최소 이동 수를 확인합니다. 수집했거나 건너뛴 원소를 선택하면 해당 퍼즐을 다시 시작합니다.
- 스킵: 실패 4회 또는 2분 30초 경과 시 SKIP 표시 (티어당 최대 3개, 핵심 스테이지는 스킵 불가)

## 진행 방식
- 수소부터 네온까지 첫 10판은 이동 제한 없이 순서대로 연습합니다. 벽에 막히면 움직이지 못한 말에 흰 테두리가 생깁니다. 안내문의 화살표는 그 말이 움직이려던 방향입니다. 이후에는 처음 한 번 난이도별로 섞고 최단 이동 수가 갑자기 늘어나는 구간을 줄여 이 브라우저에 저장합니다. 이미 저장된 순서는 유지됩니다. 진행 중인 판은 다시 열면 처음 위치에서 시작합니다. 성공 직후 나갔다면 아직 풀지 않은 판으로 이어집니다.
- 11판부터는 게임판에 그 판의 규칙 하나가 표시됩니다. ‘사용법’을 열면 해당 판의 특수 칸 규칙을 함께 볼 수 있습니다.
- 성공 화면의 탐사선은 서로 다른 원소를 모을 때마다 지구에 가까워집니다. ‘귀환 신호’는 전체 119개 중 모은 수를, ‘다음 교신’은 다음 메시지까지 남은 수를 보여 줍니다.
- 첫 원소와 이후 10개 단위로 새 교신이 열립니다. 110개 이후에는 9개를 더 모으면 됩니다. 원소 도감의 ‘교신 기록’에서 받은 메시지를 다시 읽을 수 있습니다. 같은 판을 다시 풀어도 수집 수는 늘지 않습니다.
- 탐사선의 기록을 복원하는 이야기입니다. 서로 다른 119판을 모두 클리어하면 귀환 엔딩이 열립니다. 건너뛴 판은 도감에서 다시 도전할 수 있습니다. 마지막 판을 마치면 미수집 판을 먼저 찾습니다.
- 첫 귀환 화면과 완성한 도감에서 최고 기록 기준으로 모은 별과 별 3개를 달성한 판 수를 확인하세요. 별점이 없는 예전 기록은 ‘등급 미정’으로 따로 표시됩니다. ‘교신 다시 보기’로 마지막 교신부터 읽을 수 있습니다.
- 결과 화면에서 이번 기록과 최소 이동 수를 비교하고 다시 도전할 수 있습니다. 119번째 원소는 게임 속 가상 기록입니다.
- JSON 로드 실패 시 랜덤 스테이지로 진행됩니다.
- 수소에서는 두 말에 표시된 화살표로 첫 이동 방향을 확인할 수 있습니다. 리튬에서는 파란 타일에 올라간 말이 한 칸 더 미끄러집니다.
- 상단에 남은 이동 수 바가 표시됩니다.

두 말이 한 칸에 있으면 초록과 빨강을 반씩 표시합니다. 막힌 입력은 이동 수나 반전 효과를 소모하지 않습니다.

## 특수 타일(있는 경우)
- 회색 벽은 두 말 모두 통과할 수 없습니다.
- 파란 칸의 빗금 세 개는 같은 방향으로 한 칸 더 미끄러진다는 표시입니다.
- 글자가 있는 원에 들어가면 같은 글자의 포털로 이동합니다.
- 주황색 ×는 초록 원만 막습니다.
- 등호가 있는 분홍 마름모에 닿으면 다음 한 수에 두 말이 같은 방향으로 움직입니다.

## 팁
- 녹색 유닛과 빨간 유닛을 동시에 계획하세요.
- 한 말이 가장자리에 닿아 멈추면 다른 방향으로 움직이거나 한 수 되돌려 보세요.

---

## Overview
Tangle-Ops is a grid-based puzzle game. Move the green unit while the red
entangled unit moves in the opposite direction. Clear a stage by placing both
units on their target frames at the same time.

## Win Condition
Place the green circle in the round frame and the red square in the square frame at the same time. The dotted line shows the link between the pieces. You do not need to follow it.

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
- Tap `?` beside the element name to see its details in the message area.
- In Lithium, select Hint and then Show move to see the next direction.
- Earn three stars for a shortest path, two for one or two extra moves, or one for finishing. Hints are free and undone moves do not count. Results rate this run. The Archive rates your best, including older records once you replay that puzzle.
- After two distinct clears, open the Archive for a daily replay from your collection. The puzzle changes with your device’s local date. Today’s best is separate from your all-time best. Switching puzzles resets the current board.
- Archive (M) shows every element, its status and your best move count. Select a recovered or skipped entry to play it again.
- Skip: appears after 4 fails or 2.5 minutes (max 3 per tier, core stages cannot be skipped)

## Stage Progression
- The first ten puzzles from Hydrogen through Neon are ordered and untimed with unlimited moves. If a wall blocks a piece, a white outline marks it. The arrow in the message shows which way that piece tried to move. Later puzzles shuffle once per tier, with nearby swaps to reduce sudden jumps in required moves. Existing saved orders stay the same in this browser. Unfinished puzzles restart at their initial positions. After a win, reopening continues with a missing entry.
- From puzzle 11, look for a rule on the board. Open How to play to see all the special tiles used in that puzzle.
- Each new element brings the probe closer to Earth. The return signal counts distinct elements out of 119. The next transmission counter shows how many more you need for another message.
- Unlock a transmission on your first entry, every ten entries through 110, and at 119. Read past messages in the Archive’s Signal log. Replays do not increase the collection count.
- The first homecoming and the completed Archive show stars earned and perfect clears from your best records. Older entries without ratings are counted separately as unrated. Select Signal log to read the latest message first.
- Restore all 119 distinct entries to bring the probe home. Skipped puzzles do not count until cleared. At the end of the sequence, unfinished puzzles come first. The 119th element is fictional in this story.
- Compare the current move count with your best and replay from the result screen.
- If JSON loading fails, the game uses random stages.
- In Hydrogen, arrows on both units preview the first move. In Lithium, a unit landing on blue slides one extra square.
- A move limit bar appears at the top when active.

When both pieces share a square, each color fills one half. A blocked input preserves the move count and any pending inversion.

## Special Tiles (if present)
- Gray walls block both pieces.
- Three slashes on blue slide a piece one extra square in the same direction.
- A lettered portal takes the piece to the other portal with that letter.
- An orange × blocks only the green circle.
- A pink diamond with an equals sign makes both pieces move in the same direction on the next turn.

## Tips
- Plan both units together, not just the green one.
- If one piece is blocked by the edge, try another direction or undo your last step.
