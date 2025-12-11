Welcome to the cs_study wiki!
<div class="A e  " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="o" style="width: 1467.21px; text-wrap: wrap; overflow-x: hidden;"><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box;"><code class="language-markdown" style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;"># 📌 Wiki 소개

단순 기능 구현을 넘어 성능 병목과 장애 상황을 적극적으로 해결하고 개선한 경험들을 Wiki에 상세히 기록했습니다.

---

## 🚀 개선사항

### 커뮤니티 게시판 성능 개선

- [커뮤니티 1차 성능 개선 ‐ 데드락 문제 해결](커뮤니티-1차-성능-개선-‐-데드락-문제-해결) (feat. JPQL 및 네이티브 쿼리 도입)
- [커뮤니티 2차 성능 개선 ‐ Redis 기반 카운터 시스템 구축](커뮤니티-2차-성능-개선-‐-Redis-기반-카운터-시스템-구축) (feat. Lua Script를 활용한 동시성 제어 및 Write-Behind 패턴)
- [커뮤니티 3차 성능 개선 ‐ DB 쿼리 최적화 및 캐싱 전략](커뮤니티-3차-성능-개선-‐-DB-쿼리-최적화-및-캐싱-전략) (feat. 복합 인덱스, N+1 해결, Bulk MGET 최적화)

---

## 🛠️ 트러블 슈팅

- [카운터 정합성과 동시성을 유지하며 성능 향상의 어려움](카운터-정합성과-동시성을-유지하며-성능-향상의-어려움)

---

## ⚙ 기타

- [[이론] Redis Lua Script와 원자적 연산]([이론]-Redis-Lua-Script와-원자적-연산)
- [[이론] Write-Behind 패턴과 Event Queue 기반 비동기 동기화]([이론]-Write-Behind-패턴과-Event-Queue-기반-비동기-동기화)
</code></pre><hr><p style="display: inline;">이제 각 페이지 상세 내용을 작성해드릴까요? 어떤 페이지부터 시작할까요?</p><ol style="padding-inline-start: 1.5em;"><li><strong>커뮤니티 1차 성능 개선 - 데드락 문제 해결</strong></li><li><strong>커뮤니티 2차 성능 개선 - Redis 기반 카운터 시스템 구축</strong></li><li><strong>커뮤니티 3차 성능 개선 - DB 쿼리 최적화 및 캐싱 전략</strong></li><li><strong>카운터 정합성과 동시성을 유지하며 성능 향상의 어려움</strong><span> </span>(트러블슈팅)</li></ol></span></div><div class="A R  " style="color: rgb(204, 204, 204); display: inline-block; gap: 0px; align-items: flex-start; padding: 8px 0px; flex-direction: column; position: relative; margin: 4px 0px; text-align: left; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="R" style="display: inline-block; margin: 0px 0px 4px; position: relative;"><div class="Ee" style="white-space: pre-wrap; border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 6px; background-color: rgb(49, 49, 49); padding: 4px 6px; display: inline-block; max-width: 100%; overflow: auto hidden; user-select: text;"><div class="_t" style="display: flex; flex-direction: column; gap: 4px; max-width: fit-content; position: relative;"><div><div class="ae on" style="white-space: pre-wrap; overflow: auto hidden; transition: max-height 0.3s ease-in-out; position: relative; max-height: 250px;"><span>맨상위가 커뮤니티로 하고 
그아래에 이 페이지 
# 📌 Wiki 소개

단순 기능 구현을 넘어 성능 병목과 장애 상황을 적극적으로 해결하고 개선한 경험들을 Wiki에 상세히 기록했습니다.

---

## 🚀 개선사항

### 커뮤니티 게시판 성능 개선

- [커뮤니티 1차 성능 개선 ‐ 데드락 문제 해결](커뮤니티-1차-성능-개선-‐-데드락-문제-해결) (feat. JPQL 및 네이티브 쿼리 도입)
- [커뮤니티 2차 성능 개선 ‐ Redis 기반 카운터 시스템 구축](커뮤니티-2차-성능-개선-‐-Redis-기반-카운터-시스템-구축) (feat. Lua Script를 활용한 동시성 제어 및 Write-Behind 패턴)
- [커뮤니티 3차 성능 개선 ‐ DB 쿼리 최적화 및 캐싱 전략](커뮤니티-3차-성능-개선-‐-DB-쿼리-최적화-및-캐싱-전략) (feat. 복합 인덱스, N+1 해결, Bulk MGET 최적화)

---

## 🛠️ 트러블 슈팅

- [카운터 정합성과 동시성을 유지하며 성능 향상의 어려움](카운터-정합성과-동시성을-유지하며-성능-향상의-어려움)

---

## ⚙ 기타

- [[이론] Redis Lua Script와 원자적 연산]([이론]-Redis-Lua-Script와-원자적-연산)
- [[이론] Write-Behind 패턴과 Event Queue 기반 비동기 동기화]([이론]-Write-Behind-패턴과-Event-Queue-기반-비동기-동기화)
 그다음 하위에 각각 페이지에 자</span><div class="en" style="position: absolute; bottom: 0px; left: 0px; right: 0px; height: 50px; background: linear-gradient(rgba(0, 0, 0, 0) 0%, rgb(49, 49, 49) 100%) 0% 0% / auto repeat scroll padding-box border-box rgba(0, 0, 0, 0); pointer-events: none;"></div></div><div class="ce" style="display: flex; align-items: flex-end; justify-content: flex-end; opacity: 0.9;"></div></div></div></div></div></div><div class="A e  " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="o" style="width: 1467.21px; text-wrap: wrap; overflow-x: hidden;"><p style="display: inline; margin-top: 0px;">알겠습니다! GitHub Wiki 구조를 정리하면:</p><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box;"><code style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">📁 Wiki
├── 🏠 Home (메인)
├── 📂 커뮤니티 (소개 페이지 - 위에서 작성한 내용)
│   ├── 커뮤니티 1차 성능 개선 ‐ 데드락 문제 해결
│   ├── 커뮤니티 2차 성능 개선 ‐ Redis 기반 카운터 시스템 구축
│   ├── 커뮤니티 3차 성능 개선 ‐ DB 쿼리 최적화 및 캐싱 전략
│   ├── 카운터 정합성과 동시성을 유지하며 성능 향상의 어려움
│   ├── [이론] Redis Lua Script와 원자적 연산
│   └── [이론] Write-Behind 패턴과 Event Queue 기반 비동기 동기화
</code></pre><hr><p style="display: inline;">이제 각 하위 페이지 내용을 작성해드릴게요. 어떤 페이지부터 시작할까요?</p><ol style="padding-inline-start: 1.5em;"><li><strong>커뮤니티 1차 성능 개선 - 데드락 문제 해결</strong></li><li><strong>커뮤니티 2차 성능 개선 - Redis 기반 카운터 시스템 구축</strong></li><li><strong>커뮤니티 3차 성능 개선 - DB 쿼리 최적화 및 캐싱 전략</strong></li><li><strong>카운터 정합성과 동시성을 유지하며 성능 향상의 어려움</strong></li><li><strong>[이론] Redis Lua Script와 원자적 연산</strong></li><li><strong>[이론] Write-Behind 패턴과 Event Queue 기반 비동기 동기화</strong></li></ol><p style="display: inline;">순서대로 1번부터 작성해드릴까요?</p></span></div><div class="A R  " style="color: rgb(204, 204, 204); display: inline-block; gap: 0px; align-items: flex-start; padding: 8px 0px; flex-direction: column; position: relative; margin: 4px 0px; text-align: left; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="R" style="display: inline-block; margin: 0px 0px 4px; position: relative;"><div class="Ee" style="white-space: pre-wrap; border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 6px; background-color: rgb(49, 49, 49); padding: 4px 6px; display: inline-block; max-width: 100%; overflow: auto hidden; user-select: text;"><div class="_t" style="display: flex; flex-direction: column; gap: 4px; max-width: fit-content; position: relative;"><div><div class="ae " style="white-space: pre-wrap; overflow: auto hidden; transition: max-height 0.3s ease-in-out;"><span>응 이번부터 순서대로</span></div></div></div></div></div></div><div class="A e  " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="o" style="width: 1467.21px; text-wrap: wrap; overflow-x: hidden;"><p style="display: inline; margin-top: 0px;">좋습니다! 먼저 1번 페이지부터 작성하겠습니다. 기존 코드를 다시 확인해서 데드락 관련 부분을 살펴볼게요.</p></span></div><div class="A e Ce " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gt" style="width: 1467.21px;"><div class="Ze" style="position: relative;"><summary class="_e" style="list-style: none; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; max-width: 100%; overflow: hidden;"><span><span class="or" style="font-weight: 700; margin-right: 4px;">Bash<span> </span></span><span class="er" style="color: rgb(157, 157, 157); word-break: break-all; overflow-wrap: anywhere; min-width: 0px; flex: 1 1 0%;">데드락 관련 커밋 확인</span></span></summary><div class="rr" style="border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 5px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(31, 31, 31); margin: 8px 0px; max-width: 100%; font-size: 1em; align-items: start;"><div class="ir" style="display: grid; grid-template-columns: max-content 1fr;"><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: none; padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">IN</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">git log --oneline --all --grep="데드락" | head -10</pre></div></div><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: 0.6px solid rgb(69, 69, 69); padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">OUT</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><div class="mt" style="background-color: rgba(0, 0, 0, 0); white-space: pre; overflow-x: auto; max-width: 100%; min-width: 0px; width: 1418.08px; box-sizing: border-box;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">bee33f5e refactor :  데드락 방지와 동시성 오류 방지하기 위해 jpql과 native query를 사용한 리펙토링
97eec451 refactor: 커뮤니티 동시성 제어 및 데드락 방지 개선
f0416054 refactor:jpql로 변경 (Select하지않고 바로 UPDATE하는방법으로 기존의 x-lock 동시보유 시도 데드락 해결 )
889db5f2 refactor :  데드락 방지와 동시성 오류 방지하기 위해 jpql과 native query를 사용한 리펙토링
6b96f6db refactor: 커뮤니티 동시성 제어 및 데드락 방지 개선
9966e070 refactor:jpql로 변경 (Select하지않고 바로 UPDATE하는방법으로 기존의 x-lock 동시보유 시도 데드락 해결 )
47b47573 test: pr안올릴거 데드락 근본적 문제 분석
47e0ac42 test: k6 테스트로 데드락 현상 나타나는것 발견 -&gt; 모니터링으로 확인 -&gt; 낙관적락과 redis로 해결 -&gt; 다른 브랜치에서 코드 리팩토링하고 pr할것 (여기는 개별적인 성능 테스트임 pr안올림)</pre></div></div></div></div></div></div></div></div><div class="A e Ce " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gt" style="width: 1467.21px;"><div class="Ze" style="position: relative;"><summary class="_e" style="list-style: none; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; max-width: 100%; overflow: hidden;"><span><span class="or" style="font-weight: 700; margin-right: 4px;">Bash<span> </span></span><span class="er" style="color: rgb(157, 157, 157); word-break: break-all; overflow-wrap: anywhere; min-width: 0px; flex: 1 1 0%;">deadlock 관련 커밋 확인</span></span></summary><div class="rr" style="border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 5px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(31, 31, 31); margin: 8px 0px; max-width: 100%; font-size: 1em; align-items: start;"><div class="ir" style="display: grid; grid-template-columns: max-content 1fr;"><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: none; padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">IN</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">git log --oneline --all --grep="deadlock" | head -10</pre></div></div><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: 0.6px solid rgb(69, 69, 69); padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">OUT</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden;"><div class="mt" style="background-color: rgba(0, 0, 0, 0); white-space: pre; overflow-x: auto; max-width: 100%; min-width: 0px; width: 1418.08px; box-sizing: border-box;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">0</pre></div></div></div></div></div></div></div></div><div class="A e  " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="o" style="width: 1467.21px; text-wrap: wrap; overflow-x: hidden;"><p style="display: inline; margin-top: 0px;">데드락 해결 관련 커밋을 찾았습니다. 상세 변경 내용을 확인해보겠습니다.</p></span></div><div class="A e Ce " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gt" style="width: 1467.21px;"><div class="Ze" style="position: relative;"><summary class="_e" style="list-style: none; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; max-width: 100%; overflow: hidden;"><span><span class="or" style="font-weight: 700; margin-right: 4px;">Bash<span> </span></span><span class="er" style="color: rgb(157, 157, 157); word-break: break-all; overflow-wrap: anywhere; min-width: 0px; flex: 1 1 0%;">데드락 해결 커밋 변경 파일 확인</span></span></summary><div class="rr" style="border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 5px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(31, 31, 31); margin: 8px 0px; max-width: 100%; font-size: 1em; align-items: start;"><div class="ir" style="display: grid; grid-template-columns: max-content 1fr;"><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: none; padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">IN</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">git show bee33f5e --stat</pre></div></div><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: 0.6px solid rgb(69, 69, 69); padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">OUT</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><div class="mt" style="background-color: rgba(0, 0, 0, 0); white-space: pre; overflow-x: auto; max-width: 100%; min-width: 0px; width: 1418.08px; box-sizing: border-box;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">commit bee33f5e93198c685e841b889fe770f0ba0440df
Author: ohhalim &lt;ohhalim777@gmail.com&gt;
Date:   Tue Nov 25 18:38:47 2025 +0900

    refactor :  데드락 방지와 동시성 오류 방지하기 위해 jpql과 native query를 사용한 리펙토링

 .../repository/CommunityCommentLikeRepository.java |   8 +-
 .../repository/CommunityPostLikeRepository.java    |   8 +-
 .../repository/CommunityPostRepository.java        |   4 +
 .../community/service/CommunityCommentService.java |  46 +++---
 .../community/service/CommunityCountService.java   | 166 +++++++++------------
 5 files changed, 110 insertions(+), 122 deletions(-)</pre></div></div></div></div></div></div></div></div><div class="A e Ce " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gt" style="width: 1467.21px;"><div class="Ze" style="position: relative;"><summary class="_e" style="list-style: none; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; max-width: 100%; overflow: hidden;"><span><span class="or" style="font-weight: 700; margin-right: 4px;">Bash<span> </span></span><span class="er" style="color: rgb(157, 157, 157); word-break: break-all; overflow-wrap: anywhere; min-width: 0px; flex: 1 1 0%;">JPQL 변경 커밋 확인</span></span></summary><div class="rr" style="border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 5px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(31, 31, 31); margin: 8px 0px; max-width: 100%; font-size: 1em; align-items: start;"><div class="ir" style="display: grid; grid-template-columns: max-content 1fr;"><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: none; padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">IN</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">git show f0416054 --stat</pre></div></div><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: 0.6px solid rgb(69, 69, 69); padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">OUT</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><div class="mt" style="background-color: rgba(0, 0, 0, 0); white-space: pre; overflow-x: auto; max-width: 100%; min-width: 0px; width: 1418.08px; box-sizing: border-box;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">commit f0416054a6d908a8a48b729313c325f3e14550bd
Author: ohhalim &lt;ohhalim777@gmail.com&gt;
Date:   Mon Nov 24 15:36:37 2025 +0900

    refactor:jpql로 변경 (Select하지않고 바로 UPDATE하는방법으로 기존의 x-lock 동시보유 시도 데드락 해결 )

 .../repository/CommunityCommentLikeRepository.java |   8 ++
 .../repository/CommunityCommentRepository.java     |  12 +--
 .../repository/CommunityPostLikeRepository.java    |   8 ++
 .../repository/CommunityPostRepository.java        |  18 ++--
 .../community/service/CommunityCountService.java   | 103 +++++++++++++--------
 5 files changed, 95 insertions(+), 54 deletions(-)</pre></div></div></div></div></div></div></div></div><div class="A e Ae " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gt" style="width: 1467.21px;"><div class="Ze" style="position: relative;"><summary class="_e" style="list-style: none; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; max-width: 100%; overflow: hidden;"><span><span class="or" style="font-weight: 700; margin-right: 4px;">Bash<span> </span></span><span class="er" style="color: rgb(157, 157, 157); word-break: break-all; overflow-wrap: anywhere; min-width: 0px; flex: 1 1 0%;">JPQL 변경 상세 diff 확인</span></span></summary><div class="rr" style="border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 5px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(31, 31, 31); margin: 8px 0px; max-width: 100%; font-size: 1em; align-items: start;"><div class="ir" style="display: grid; grid-template-columns: max-content 1fr;"><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: none; padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">IN</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">git show f0416054 --no-stat -p</pre></div></div><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: 0.6px solid rgb(69, 69, 69); padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">OUT</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><div class="mt" style="background-color: rgba(0, 0, 0, 0); white-space: pre; overflow-x: auto; max-width: 100%; min-width: 0px; width: 1418.08px; box-sizing: border-box;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">Exit code 128
fatal: unrecognized argument: --no-stat</pre></div></div></div></div></div></div></div></div><div class="A e Ce " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="gt" style="width: 1467.21px;"><div class="Ze" style="position: relative;"><summary class="_e" style="list-style: none; display: -webkit-box; -webkit-line-clamp: 2; -webkit-box-orient: vertical; max-width: 100%; overflow: hidden;"><span><span class="or" style="font-weight: 700; margin-right: 4px;">Bash<span> </span></span><span class="er" style="color: rgb(157, 157, 157); word-break: break-all; overflow-wrap: anywhere; min-width: 0px; flex: 1 1 0%;">JPQL 변경 상세 diff 확인</span></span></summary><div class="rr" style="border-color: rgb(69, 69, 69); border-style: solid; border-width: 0.6px; border-image: none 100% / 1 / 0 stretch; border-radius: 5px; background: none 0% 0% / auto repeat scroll padding-box border-box rgb(31, 31, 31); margin: 8px 0px; max-width: 100%; font-size: 1em; align-items: start;"><div class="ir" style="display: grid; grid-template-columns: max-content 1fr;"><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: none; padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">IN</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">git show f0416054 -p | head -200</pre></div></div><div class="lo" style="grid-column: 1 / -1; display: grid; grid-template-columns: subgrid; border-top: 0.6px solid rgb(69, 69, 69); padding: 4px;"><div class="tr" style="grid-column: 1; color: rgb(157, 157, 157); text-align: left; opacity: 0.5; padding: 4px 8px 4px 4px; font-family: monospace; font-size: 0.85em;">OUT</div><div class="b" style="grid-column: 2; white-space: pre-wrap; word-break: break-word; margin: 0px; padding: 4px; max-height: 60px; mask-image: linear-gradient(rgb(24, 24, 24) 40px, rgba(0, 0, 0, 0) 60px); overflow: hidden; cursor: pointer;"><div class="mt" style="background-color: rgba(0, 0, 0, 0); white-space: pre; overflow-x: auto; max-width: 100%; min-width: 0px; width: 1418.08px; box-sizing: border-box;"><pre style="margin-block: 0px; overflow: hidden; font-family: monospace; font-size: 0.85em;">commit f0416054a6d908a8a48b729313c325f3e14550bd
Author: ohhalim &lt;ohhalim777@gmail.com&gt;
Date:   Mon Nov 24 15:36:37 2025 +0900

    refactor:jpql로 변경 (Select하지않고 바로 UPDATE하는방법으로 기존의 x-lock 동시보유 시도 데드락 해결 )

diff --git a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentLikeRepository.java b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentLikeRepository.java
index e67c99a4..a65544e5 100644
--- a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentLikeRepository.java
+++ b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentLikeRepository.java
@@ -2,6 +2,9 @@ package com.homesweet.homesweetback.domain.community.repository;
 
 import com.homesweet.homesweetback.domain.auth.entity.User;
 import org.springframework.data.jpa.repository.JpaRepository;
+import org.springframework.data.jpa.repository.Modifying;
+import org.springframework.data.jpa.repository.Query;
+import org.springframework.data.repository.query.Param;
 import com.homesweet.homesweetback.domain.community.entity.*;
 
 import java.util.Optional;
@@ -15,4 +18,9 @@ import java.util.Optional;
 public interface CommunityCommentLikeRepository extends JpaRepository&lt;CommunityCommentLikeEntity, Long&gt; {
     Optional&lt;CommunityCommentLikeEntity&gt; findByCommentAndUser(CommunityCommentEntity comment, User user);
     boolean existsByComment_CommentIdAndUser_Id(Long commentId, Long userId);
+
+    // jpql로 s-lock거치지 않고 바로 x-lock 획득
+    @Modifying(clearAutomatically = true, flushAutomatically = true)
+    @Query("DELETE FROM CommunityCommentLikeEntity cl WHERE cl.comment.commentId = :commentId AND cl.user.id = :userId")
+    int deleteByCommentIdAndUserId(@Param("commentId") Long commentId, @Param("userId") Long userId);
 }
\ No newline at end of file
diff --git a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentRepository.java b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentRepository.java
index 360f6c5c..373576c0 100644
--- a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentRepository.java
+++ b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityCommentRepository.java
@@ -1,13 +1,11 @@
 package com.homesweet.homesweetback.domain.community.repository;
 
-import jakarta.persistence.LockModeType;
 import org.springframework.data.jpa.repository.JpaRepository;
-import org.springframework.data.jpa.repository.Lock;
+import org.springframework.data.jpa.repository.Modifying;
 import org.springframework.data.jpa.repository.Query;
 import org.springframework.data.repository.query.Param;
 import com.homesweet.homesweetback.domain.community.entity.*;
 import java.util.List;
-import java.util.Optional;
 
 /**
  * CommunityComment 레포
@@ -21,9 +19,9 @@ public interface CommunityCommentRepository extends JpaRepository&lt;CommunityComme
     // 특정 게시글의 댓글 조회
     List&lt;CommunityCommentEntity&gt; findByPost_PostIdAndIsDeletedFalse(Long postId);
 
-    // 비관적 락을 사용한 댓글 조회 (동시성 제어용)
-    @Lock(LockModeType.PESSIMISTIC_WRITE)
-    @Query("SELECT c FROM CommunityCommentEntity c WHERE c.commentId = :commentId")
-    Optional&lt;CommunityCommentEntity&gt; findByIdWithPessimisticLock(@Param("commentId") Long commentId);
+    // jpql로 s-lock거치지 않고 바로 x-lock 획득
+    @Modifying(clearAutomatically = true, flushAutomatically = true)
+    @Query("UPDATE CommunityCommentEntity c SET c.likeCount = c.likeCount + :delta WHERE c.commentId = :commentId")
+    int updateLikeCount(@Param("commentId") Long commentId, @Param("delta") int delta);
 
 }
diff --git a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostLikeRepository.java b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostLikeRepository.java
index 460c9e46..79c558b8 100644
--- a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostLikeRepository.java
+++ b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostLikeRepository.java
@@ -2,6 +2,9 @@ package com.homesweet.homesweetback.domain.community.repository;
 
 import com.homesweet.homesweetback.domain.auth.entity.User;
 import org.springframework.data.jpa.repository.JpaRepository;
+import org.springframework.data.jpa.repository.Modifying;
+import org.springframework.data.jpa.repository.Query;
+import org.springframework.data.repository.query.Param;
 import com.homesweet.homesweetback.domain.community.entity.*;
 
 import java.util.Optional;
@@ -16,4 +19,9 @@ import java.util.Optional;
 public interface CommunityPostLikeRepository extends JpaRepository&lt;CommunityPostLikeEntity, Long&gt; {
     Optional&lt;CommunityPostLikeEntity&gt; findByPostAndUser(CommunityPostEntity post, User user);
     boolean existsByPost_PostIdAndUser_Id(Long postId, Long userId);
+
+    // jpql로 s-lock거치지 않고 바로 x-lock 획득
+    @Modifying(clearAutomatically = true, flushAutomatically = true)
+    @Query("DELETE FROM CommunityPostLikeEntity pl WHERE pl.post.postId = :postId AND pl.user.id = :userId")
+    int deleteByPostIdAndUserId(@Param("postId") Long postId, @Param("userId") Long userId);
 }
\ No newline at end of file
diff --git a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostRepository.java b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostRepository.java
index 317b179f..80dd787d 100644
--- a/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostRepository.java
+++ b/src/main/java/com/homesweet/homesweetback/domain/community/repository/CommunityPostRepository.java
@@ -1,9 +1,8 @@
 package com.homesweet.homesweetback.domain.community.repository;
 
 import com.homesweet.homesweetback.domain.community.entity.CommunityPostEntity;
-import jakarta.persistence.LockModeType;
 import org.springframework.data.jpa.repository.JpaRepository;
-import org.springframework.data.jpa.repository.Lock;
+import org.springframework.data.jpa.repository.Modifying;
 import org.springframework.data.jpa.repository.Query;
 import org.springframework.data.repository.query.Param;
 
@@ -24,11 +23,16 @@ public interface CommunityPostRepository extends JpaRepository&lt;CommunityPostEnti
     // 특정 게시글 조회
     Optional&lt;CommunityPostEntity&gt; findByPostIdAndIsDeletedFalse(Long postId);
 
-    // 비관적 락을 사용한 게시글 조회 (동시성 제어용)
-    @Lock(LockModeType.PESSIMISTIC_WRITE)
-    @Query("SELECT p FROM CommunityPostEntity p WHERE p.postId = :postId AND p.isDeleted = false")
-    Optional&lt;CommunityPostEntity&gt; findByPostIdAndIsDeletedFalseWithPessimisticLock(@Param("postId") Long postId);
-
     // 페이지네이션 쿼리 메서드
     Page&lt;CommunityPostEntity&gt; findByIsDeletedFalse(Pageable pageable);
+
+    // jpql로 s-lock거치지 않고 바로 x-lock 획득
+    @Modifying(clearAutomatically = true, flushAutomatically = true)
+    @Query("UPDATE CommunityPostEntity p SET p.viewCount = p.viewCount + 1 WHERE p.postId = :postId AND p.isDeleted = false")
+    int incrementViewCount(@Param("postId") Long postId);
+
+    // jpql로 s-lock거치지 않고 바로 x-lock 획득
+    @Modifying(clearAutomatically = true, flushAutomatically = true)
+    @Query("UPDATE CommunityPostEntity p SET p.likeCount = p.likeCount + :delta WHERE p.postId = :postId AND p.isDeleted = false")
+    int updateLikeCount(@Param("postId") Long postId, @Param("delta") int delta);
 }
\ No newline at end of file
diff --git a/src/main/java/com/homesweet/homesweetback/domain/community/service/CommunityCountService.java b/src/main/java/com/homesweet/homesweetback/domain/community/service/CommunityCountService.java
index 78e9c788..05155ab0 100644
--- a/src/main/java/com/homesweet/homesweetback/domain/community/service/CommunityCountService.java
+++ b/src/main/java/com/homesweet/homesweetback/domain/community/service/CommunityCountService.java
@@ -18,8 +18,6 @@ import lombok.RequiredArgsConstructor;
 import org.springframework.stereotype.Service;
 import org.springframework.transaction.annotation.Transactional;
 
-import java.util.Optional;
-
 /**
  * Community Count 서비스
  *
@@ -38,38 +36,52 @@ public class CommunityCountService {
     private final UserRepository userRepository;
     private final NotificationSendService notificationSendService;
     /**
-     * 게시글 조회수 증가 (동시성 제어 적용)
+     * 게시글 조회수 증가 (Atomic Query로 동시성 제어)
+     * S-LOCK → X-LOCK 업그레이드 데드락 방지
      */
     @Transactional
     public void increaseViewCount(Long postId) {
-        CommunityPostEntity post = postRepository.findByPostIdAndIsDeletedFalseWithPessimisticLock(postId)
-                .orElseThrow(() -&gt; new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND));
-        post.increaseViewCount();
+        int updated = postRepository.incrementViewCount(postId);
+        if (updated == 0) {
+            throw new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND);
+        }
     }
 
     /**
-     * 게시글 좋아요 토글화 (동시성 제어 적용)
+     * 게시글 좋아요 토글화 (Atomic Query + Resource Ordering)
+     * 부모 테이블(posts) 먼저 UPDATE → 자식 테이블(post_likes) INSERT/DELETE
+     * FK S-LOCK 데드락 방지
      */
     @Transactional
     public void togglePostLike(Long postId, Long userId) {
-        CommunityPostEntity post = postRepository.findByPostIdAndIsDeletedFalseWithPessimisticLock(postId)
-                .orElseThrow(() -&gt; new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND));
-        User user = userRepository.findById(userId)
-                .orElseThrow(() -&gt; new CommunityException(ErrorCode.USER_NOT_FOUND));
+        // 1. 좋아요 존재 여부 확인 (락 없이 읽기만)
+        boolean exists = postLikeRepository.existsByPost_PostIdAndUser_Id(postId, userId);
 
-        Optional&lt;CommunityPostLikeEntity&gt; existingLike =
-                postLikeRepository.findByPostAndUser(post, user);
-
-        if (existingLike.isPresent()) {
-            postLikeRepository.delete(existingLike.get());
-            post.decreaseLikeCount();
+        if (exists) {
+            // 취소: 부모 먼저 UPDATE (X-LOCK) → 자식 DELETE
+            int updated = postRepository.updateLikeCount(postId, -1);
+            if (updated == 0) {
+                throw new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND);
+            }
+            postLikeRepository.deleteByPostIdAndUserId(postId, userId);
         } else {
+            // 추가: 부모 먼저 UPDATE (X-LOCK) → 자식 INSERT
+            int updated = postRepository.updateLikeCount(postId, 1);
+            if (updated == 0) {
+                throw new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND);
+            }
+
+            // 엔티티 조회 및 좋아요 생성
+            User user = userRepository.findById(userId)
+                    .orElseThrow(() -&gt; new CommunityException(ErrorCode.USER_NOT_FOUND));
+            CommunityPostEntity post = postRepository.findByPostIdAndIsDeletedFalse(postId)
+                    .orElseThrow(() -&gt; new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND));
+</pre></div></div></div></div></div></div></div></div><div class="A e  " style="color: rgb(204, 204, 204); display: flex; gap: 0px; align-items: flex-start; padding: 8px 0px 8px 30px; flex-direction: column; position: relative; user-select: text; font-family: -apple-system, &quot;system-ui&quot;, &quot;Segoe UI&quot;, Roboto, sans-serif; font-size: 13px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="o" style="width: 1467.21px; text-wrap: wrap; overflow-x: hidden;"><p style="display: inline; margin-top: 0px;">좋습니다! 데드락 문제와 해결 방법에 대한 코드를 확인했습니다. 이제<span> </span><strong>커뮤니티 1차 성능 개선 - 데드락 문제 해결</strong><span> </span>위키 페이지를 작성하겠습니다.</p><hr><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box;"><code class="language-markdown" style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;"># 커뮤니티 1차 성능 개선 ‐ 데드락 문제 해결

## 들어가며

안녕하세요.

저는 HomeSweetHome 프로젝트의 커뮤니티 게시판 담당 서버개발자입니다.

이 글에서는 커뮤니티 게시판의 좋아요/조회수 기능에서 발생한 **데드락(Deadlock) 문제**를 분석하고, JPQL 및 네이티브 쿼리를 도입하여 해결한 과정을 공유하고자 합니다.

---

## 기존 시스템 구조

커뮤니티 게시판에서는 게시글 조회수 증가, 좋아요 토글 기능이 있습니다. 기존에는 **비관적 락(PESSIMISTIC_WRITE)**을 사용하여 동시성을 제어했습니다.

### 기존 코드 구조

```java
// Repository - 비관적 락 사용
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("SELECT p FROM CommunityPostEntity p WHERE p.postId = :postId AND p.isDeleted = false")
Optional&lt;CommunityPostEntity&gt; findByPostIdAndIsDeletedFalseWithPessimisticLock(@Param("postId") Long postId);

// Service - 조회수 증가
@Transactional
public void increaseViewCount(Long postId) {
    CommunityPostEntity post = postRepository.findByPostIdAndIsDeletedFalseWithPessimisticLock(postId)
            .orElseThrow(() -&gt; new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND));
    post.increaseViewCount();
}

// Service - 좋아요 토글
@Transactional
public void togglePostLike(Long postId, Long userId) {
    CommunityPostEntity post = postRepository.findByPostIdAndIsDeletedFalseWithPessimisticLock(postId)
            .orElseThrow(() -&gt; new CommunityException(ErrorCode.COMMUNITY_POST_NOT_FOUND));
    User user = userRepository.findById(userId)
            .orElseThrow(() -&gt; new CommunityException(ErrorCode.USER_NOT_FOUND));

    Optional&lt;CommunityPostLikeEntity&gt; existingLike = postLikeRepository.findByPostAndUser(post, user);

    if (existingLike.isPresent()) {
        postLikeRepository.delete(existingLike.get());
        post.decreaseLikeCount();
    } else {
        postLikeRepository.save(new CommunityPostLikeEntity(post, user));
        post.increaseLikeCount();
    }
}
</code></pre><hr><h2>문제 정의</h2><h3>k6 부하 테스트 중 데드락 발생</h3><p style="display: inline;">k6를 활용한 부하 테스트 중 다음과 같은 에러가 빈번하게 발생했습니다:</p><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box;"><code style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">Deadlock found when trying to get lock; try restarting transaction
</code></pre><h3>데드락 발생 원인 분석</h3><p style="display: inline;">MySQL의 InnoDB에서 데드락이 발생한 근본적인 원인은<span> </span><strong>S-LOCK → X-LOCK 업그레이드 과정</strong>에서의 충돌이었습니다.</p><h4>1. SELECT FOR UPDATE의 락 획득 순서 문제</h4><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box;"><code style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">트랜잭션 A                          트랜잭션 B
─────────────────────────────────────────────────────────
1. SELECT ... FOR UPDATE (X-LOCK 대기)
                                    1. SELECT ... FOR UPDATE (X-LOCK 대기)
2. 게시글 row X-LOCK 획득
                                    2. 게시글 row X-LOCK 대기 (A가 보유)
3. 좋아요 테이블 INSERT 시도
   → FK 참조로 인해 posts 테이블 S-LOCK 필요
                                    3. 좋아요 테이블 INSERT 시도
                                       → FK 참조로 인해 posts 테이블 S-LOCK 필요
💀 DEADLOCK!
</code></pre><h4>2. FK 제약조건으로 인한 암묵적 락</h4><p style="display: inline;">좋아요 테이블(<code style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">community_post_likes</code>)이 게시글 테이블(<code style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">community_posts</code>)을 FK로 참조하고 있어, INSERT/DELETE 시 부모 테이블에<span> </span><strong>암묵적으로 S-LOCK</strong>이 걸립니다.</p><pre style="overflow-x: auto; max-width: 100%; white-space: pre; padding: 8px; border-radius: 4px; margin: 8px 0px; box-sizing: border-box;"><code style="font-family: monospace; color: rgb(208, 208, 208); background-color: rgb(60, 60, 60); padding: 2px 4px; border-radius: 3px; font-size: 0.9em; word-break: break-word;">posts 테이블                    post_likes 테이블
┌─────────────┐                ┌─────────────────┐
│ post_id (PK)│◄───FK 참조────│ post_id (FK)    │
│ like_count  │                │ user_id (FK)    │
└─────────────┘                └─────────────────┘
      │
      ▼
INSERT/DELETE 시 posts 테이블에 S-LOCK 발생
</code></pre><h4>3. 락 획득 순서 불일치</h4>
시점 | 트랜잭션 A | 트랜잭션 B
-- | -- | --
T1 | posts X-LOCK 획득 | posts X-LOCK 대기
T2 | post_likes INSERT → posts S-LOCK 필요 | -
T3 | - | posts X-LOCK 획득
T4 | - | post_likes INSERT → posts S-LOCK 필요
T5 | 💀 DEADLOCK | 💀 DEADLOCK

</span></div><br class="Apple-interchange-newline">