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
- 이동 제한이 있는 스테이지에서 제한 초과 시 실패
  - 상단에 남은 이동 수가 표시됨

## 조작 방법
처음 열면 연습판이 먼저 나타납니다. 오른쪽 버튼, 스와이프, 방향키 중 하나로 두 말을 함께 움직여 보세요. ‘게임 시작’을 누르면 저장된 판이나 첫 판으로 들어갑니다. ‘사용법’에서 언제든 다시 연습할 수 있습니다. 수소와 헬륨의 ‘힌트’는 현재 위치에서 갈 방향과 칸 수를 알려줍니다.

### 효과음
처음에는 무음입니다. 연습판이나 게임판에서 ‘소리 꺼짐’을 눌러 효과음을 켜세요. 선택은 이 브라우저에 저장됩니다.

| 상황 | 들리는 소리 | 전달하는 정보 |
| --- | --- | --- |
| 일반 이동·연습 | 서로 다가가는 두 음 | 한 번의 조작에 두 말이 반응함 |
| 막힌 이동 | 짧게 낮아지는 저음 | 위치가 바뀌지 않음 |
| 미끄러짐 | 이어서 올라가는 두 음 | 한 칸 추가로 이동함 |
| 포털·반전 | 크게 뛰었다 내려오는 음 / 나란히 올라가는 두 음 | 위치 또는 다음 이동 방향이 바뀜 |
| 성공·실패 | 맑게 올라가는 세 음 / 낮아지는 두 음 | 이번 판의 결과 |

같은 수에서 여러 일이 생기면 결과음, 포털, 미끄러짐, 반전, 일반 이동 순으로 하나만 재생합니다.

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
- 힌트는 여러 번 호출하면 순환 표시됨
- 인덱스 맵: `M` 키 또는 MAP 버튼, 클리어/스킵한 스테이지만 표시(최근 기록 순, 스킵은 브랜치로 표시)
- 스킵: 실패 4회 또는 2분 30초 경과 시 SKIP 표시 (티어당 최대 3개, 핵심 스테이지는 스킵 불가)

## 진행 방식
- 처음 시작하면 수소, 헬륨, 리튬 순서로 플레이합니다. 이후에는 난이도 구간 안에서 순서가 섞입니다.
- 캠페인은 총 119 스테이지이며, 마지막 클리어 후 처음으로 돌아갑니다.
- JSON 로드 실패 시 랜덤 스테이지로 진행됩니다.
- 수소에서는 두 말에 표시된 화살표로 첫 이동 방향을 확인할 수 있습니다. 리튬에서는 파란 타일에 올라간 말이 한 칸 더 미끄러집니다.
- 상단에 남은 이동 수 바가 표시됩니다.

## 특수 타일(있는 경우)
- 벽: 이동 불가
- 슬립 타일: 같은 방향으로 1칸 추가 이동
- 포털: 페어 포털로 즉시 이동
- 금지 타일: 녹색 유닛만 통과 불가
- 역전 타일(분홍 다이아): 다음 1턴 동안 같은 방향 이동

## 팁
- 녹색 유닛과 빨간 유닛을 동시에 계획하세요.
- 가장자리로 빨간 유닛 위치를 조절하세요.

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
- In stages with a move limit, exceeding the limit fails the stage.
  - Remaining moves are shown at the top.

## Controls
On the first visit, try a right swipe, the right arrow key or the practice button, then select Start game. How to play reopens the rehearsal without changing your puzzle. Hydrogen and Helium hints give a direction and distance from your current position.

Sound starts muted. Toggle it in the guide or game. Short synthesized cues distinguish moves, blocks, slides, portals, inversions and the end of a puzzle. Your preference is saved in this browser.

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
- Repeat hint triggers to cycle through multiple hints
- Index map: press `M` or tap MAP, shows cleared/skipped stages only (newest first, skipped shown as branches)
- Skip: appears after 4 fails or 2.5 minutes (max 3 per tier, core stages cannot be skipped)

## Stage Progression
- A new game opens with Hydrogen, Helium, and Lithium in order. Later stages shuffle within each difficulty tier.
- The campaign has 119 stages and loops back to the first after the final stage.
- If JSON loading fails, the game uses random stages.
- In Hydrogen, arrows on both units preview the first move. In Lithium, a unit landing on blue slides one extra square.
- A move limit bar appears at the top when active.

## Special Tiles (if present)
- Wall: blocks movement.
- Slip tile: forces one extra move in the same direction.
- Portal: teleports to its paired portal.
- Forbidden tile: blocks the green unit only.
- Inversion tile (pink diamond): the next move makes both units move in the same direction.

## Tips
- Plan both units together, not just the green one.
- Use the edges to control the red unit’s position.
