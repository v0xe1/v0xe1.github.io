---
title: "안드로이드 앱 리버싱 공부: 고전 게임 인증 우회"
date: 2022-04-28 12:00:00 +0900
categories: [Projects, Reversing]
tags: [android, reversing, frida, jadx, ida, hooking]
description: "다양한 안드로이드 리버싱 방법과 분석 도구를 비교하며, 고전 게임 APK의 인증 루틴을 분석해 우회한 프로젝트"
---

> 이 글은 Notion 포트폴리오에서 옮겨온 글입니다.
{: .prompt-info }

## 개요

- **기간:** 2021.11.20 ~ 2022.04.28
- **구성:** 2인
- **키워드:** Android, Reversing, Hooking

## 목표

1. 다양한 안드로이드 리버싱 방법 공부: 정적 분석, 후킹, 동적 디버깅
2. 분석 도구 장단점 비교
   - Android Studio vs APK Studio
   - jd-gui vs jadx-gui vs Luyten
3. 추억의 고전 게임을 다시 실행해 보기

## 대상

- 소울세이버 (고전 모바일 게임 APK)
- [CodeEngn](https://ch.codeengn.com/) Mobile App
- [OWASP Crackmes](https://github.com/OWASP/owasp-mstg/tree/master/Crackmes)

## 사용 도구

- **에뮬레이터:** Nox, BlueStacks, LDPlayer
- **정적 분석:** Android Studio, APK Studio, jd-gui, jadx-gui, Luyten, Eclipse, IDA
- **동적 분석:** Frida, 치트엔진
- **변환:** dex2jar

## 진행 과정 일부

인증 문자열이 `.so` ELF 파일에 있음을 확인하고 IDA로 `libjconvertor.so`를 열어, 문자열이 `NetUser_mPaint()`에서 쓰이는 것을 찾았습니다. 이 함수가 인증을 처리한다고 추정했습니다.

![NetUser_mPaint 정적 분석](/assets/img/posts/android-app-reversing/1.png)

후킹 전에 이 함수가 맞는지 검증하려고 치트엔진으로 switch 분기 값을 추적했습니다. 인증 실패 시 3을 유지하는 값을 2로 바꾸자 인증 구문을 우회할 수 있었습니다.

![치트엔진으로 인증 우회](/assets/img/posts/android-app-reversing/2.png)

## 레퍼런스

- [Frida Hooking: 가슴이 웅장해지는 후-킹](https://redteam-securitylab.tistory.com/16)

## 깨달은 점

- **jadx-gui**로 효과적인 안드로이드 정적 분석을 이해했습니다.
- **APK**의 동작 원리와 구조를 배웠습니다.
- **동적 분석 도구(Frida, 치트엔진)**로 다양한 APK 조작 방법을 이해했습니다.
- **후킹**에 성공하려면 여러 조건이 필요하다는 것을 알았습니다.
- APK 버전에 맞는 안드로이드 에뮬레이터 환경 구축이 필요하다는 것을 배웠습니다.
