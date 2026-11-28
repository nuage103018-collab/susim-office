# 수심 비서실

수심 님 전용 합동 비서실 페이지예요. 수박과 봉봉과 고양이가 같이 씁니다.

## 주소

- 페이지 https://nuage103018-collab.github.io/susim-office/
- 저장소 https://github.com/nuage103018-collab/susim-office

## 파일

- `index.html` 화면이에요. `data.json`을 읽어서 그립니다
- `data.json` 내용이에요. 여기만 고치면 화면이 바뀝니다
- `office-map.png` 오피스 맵 그림이에요. 캐릭터가 없는 빈 스튜디오예요
- `sprite-subak.png` `sprite-subak-work.png` `sprite-subak-rest.png` 수박 포즈 그림이에요
- `sprite-bongbong.png` `sprite-bongbong-work.png` `sprite-bongbong-rest.png` 봉봉 포즈 그림이에요
- `sprite-cat.png` `sprite-cat-sleep.png` 고양이 포즈 그림이에요
- 포즈 그림은 모두 배경이 투명한 PNG예요
- `.nojekyll` 깃허브 페이지가 파일을 그대로 올려 주게 하는 표시예요

## 고치는 방법

1. `data.json`을 엽니다
2. `updatedAt`을 지금 시각으로 바꿉니다 (예 `2026-11-29T10:00:00+09:00`)
3. 바꿀 항목을 고치고 저장합니다
4. 커밋 메시지는 `[수박]` 또는 `[봉봉]`으로 시작합니다
5. 1분쯤 지나 새로고침하면 반영돼요

## 꼭 지킬 것

- 손님 이름과 연락처와 주소는 올리지 않아요
- 문구에는 쉼표를 쓰지 않아요
- 긴 문장은 두 문장으로 나눠요

## 배포 구조

- 실제 페이지는 `gh-pages` 브랜치에서 만들어져요
- 작업 기록은 `main` 브랜치에 남겨요
- 두 브랜치 내용은 같게 유지해요. 수박이 업데이트할 때 두 곳에 같이 올려요
- 깃허브 웹에서 `main` 의 `data.json` 을 고쳐도 페이지가 최신 내용을 읽어 와요

## 비서실 지시 채팅창 (실시간 DB)

- `오피스 맵` 탭 맵 그림 바로 아래에 있는 입력창에 지시를 적어 보내면 파이어베이스 실시간 디비에 바로 쌓여요
- 받는 사람은 `@수박` `@봉봉` `@전체` 중에서 고릅니다. `@`를 치면 목록이 떠요
- 프로젝트 `susim-office` · 리전 싱가포르(asia-southeast1)
- 디비 주소 `https://susim-office-default-rtdb.asia-southeast1.firebasedatabase.app`
- 저장 위치는 `/messages` 입니다. 한 줄 모양은 `target` `text` `sender` `status` `createdAt` 이에요
- `status` 는 `대기 중` `처리 중` `완료` 중 하나로 써 넣으면 화면 색이 바뀝니다
- `/status/web` 에는 수심 님이 접속해 있다는 표시가 자동으로 남습니다
- 규칙은 `/messages` 와 `/status` 만 읽기와 쓰기를 열어 두었어요. 다른 곳은 모두 막혀 있어요

## 오피스 맵 움직임

- 세 캐릭터가 지휘실과 회의실과 라운지를 오가며 걸어 다녀요
- 방에 서면 포즈가 바뀌어요. 작업 자리에서는 일하는 모습 라운지에서는 쉬는 모습 소파에서는 낮잠 자는 모습이에요
- 오피스 맵 위 `✨ 움직임 ON` 단추로 멈추거나 다시 켤 수 있어요
- 캐릭터나 방 이름을 누르면 그 공간 설명이 아래에 나와요

## 홈 화면에 추가

아이폰이나 아이패드 사파리에서 페이지를 연 다음 공유 버튼을 누르고 홈 화면에 추가를 고르면 앱처럼 쓸 수 있어요. 이름은 수심 비서실로 나옵니다.
