---
title: "ApplePIE: WebKit 분석을 통한 Safari 취약점 탐지 (BoB 11기)"
date: 2023-03-31 18:00:00 +0900
categories: [Projects, Vulnerability Research]
tags: [bob, webkit, safari, browser, fuzzing, fuzzilli, domato, codeql, weggli]
description: "BoB 11기 팀 프로젝트 ApplePIE. WebKit 1-day 분석과 코드 오디팅·퍼징으로 Safari 취약점을 찾은 과정과 퍼징 파트 업무"
---

> 이 글은 Notion 포트폴리오에서 옮겨온 글입니다.
{: .prompt-info }

## 개요

- **기간:** 2022.09 ~ 2023.03 ([KITRI Best of the Best 11기](/posts/bob11/) 팀 프로젝트)
- **구성:** 멘토 2명, PL 1명, Fuzzing 2명, Code Audit 3명
- **키워드:** Safari, WebKit, Code Audit, 1-day Research, Fuzzing

> 다양한 브라우저에서 사용하는 WebKit의 취약점을 연구하고, 새로운 0-day 취약점을 찾아 버그바운티 플랫폼에 제보한다.

![프로젝트 주제](/assets/img/posts/bob11-applepie-safari/1.png)

![제보 결과](/assets/img/posts/bob11-applepie-safari/2.png)
_제보 6건, 인정 4건_

팀 공동 제보로 인정된 취약점은 다음과 같습니다.

- [CVE-2023-23517, CVE-2023-23518](https://support.apple.com/ko-kr/102800) (Safari 16.3)

> 두 CVE는 팀원이 코드 오디팅으로 발견했고, 저는 퍼징 파트를 맡았습니다.
{: .prompt-tip }

## 사용 기술

- Safari WebKit 브라우저 엔진
- Code Audit: weggli, CodeQL
- Fuzzing: Domato, Fuzzilli
- 1-day 연구

## 담당한 일

- 분석 환경 조사 및 구성
- 관련 1-day 취약점 분석, 보고서 작성
- Safari WebKit 퍼저 개발 및 수행

### 퍼징 팀 업무 방식

1. **퍼저 개발 환경 구축**
   - Ubuntu에서 WebKitGTK 빌드 (`--gtk --release --asan`), 서버와 두 명 모두 같은 환경으로 구성
   - 디버깅 환경 구축, 변경 사항은 git commit
2. **퍼저 디버깅**
   - 디버깅 파트를 나눠 한 명이 stderr 파일 생성을 고치는 동안 다른 한 명은 다른 쪽을 디버깅
   - 에러가 나면 즉시 보고하고 Discord·Notion에 기록해 에러 체크리스트 작성
   - 매일 저녁 각자 맡은 업무와 문제점, 추가할 기능, 개선안을 논의
3. **목업 개선:** 퍼저 완성 후 논의
4. **1-day 분석:** 매주 수요일 1-day 발표

## 깨달은 점

- 분석 환경을 만들면서 WebKit 빌드 기록을 매번 남겨, 다음 버전을 어떻게 빌드하고 진행해야 하는지 명확히 이해하고 빠르게 진행할 수 있었습니다.
- 브라우저 취약점이 어떻게 발생하는지, WebKit이 어디서 취약한지, 1-day의 분포와 패턴을 이해했습니다.
- 브라우저 퍼징의 동작 원리와 개발 방향, 유지 관리를 처음 배웠습니다. weggli로 의심 지점을 얻는 데까지는 좋았지만, 해당 컴포넌트에 대한 이해가 부족해 결국 취약점 트리거에 실패한 것이 아쉬웠습니다.
