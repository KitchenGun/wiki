---
title: "FrontLine의 장갑차 관문에 대전차 무기를 추가한 이유"
description: "장갑차를 만났을 때와 만나기 전에 플레이어가 할 선택. M72 LAW와 빠른 직사 강화인 판처파우스트 3를 기획한 이유."
date: 2026-12-06
tags: [frontline, unreal, animation]
draft: false
visibility: public
aliases: []
related: [frontline-enemy-artwork]
slug: frontline-law-pzf3
status: "evergreen"
source_type: "compiled"
source_url: ""
captured_at: "2026-12-06"
owner: "kang"
decision_summary: "장갑차 관문에 기존 무장과 대전차 무기 두 경로를 남기고, LAW의 빠른 직사 강화로 판처파우스트 3를 배치했다."
next_actions: []
---

FrontLine의 개성 관문에 등장하는 장갑차는 대전차 무기가 없어도 넘어갈 수 있도록 기획했다. 평소 쓰던 무기로 약점을 노리는 길은 남겨 두고, 관문 전에 PX에서 장비를 준비한 플레이어에게는 차량 자체를 상대하는 선택을 주고 싶었다. 그 첫 무기가 M72 LAW다.

![왼쪽은 M72 LAW, 오른쪽은 판처파우스트 3를 어깨에 든 FrontLine 캐릭터](./assets/frontline-law-pzf3.png)

## 관문 전에 고르는 M72 LAW

LAW는 기본 무장으로 지급하는 대신 PX에서 탄약과 함께 준비하는 추가 무장으로 잡았다. 장갑차를 만난 뒤에 무엇을 쏠지만 고르는 것이 아니라, 만나기 전에 무엇을 챙길지도 플레이의 일부로 만들기 위해서다.

![M72 LAW를 든 캐릭터의 발사 애니메이션](./assets/01_law_fire_realspeed.gif)

## 빠른 직사를 고르면 판처파우스트 3

LAW 다음 강화는 피해량보다 탄이 날아가는 방식으로 구분했다. 기획한 두 방향은 빠른 직사와 느린 유도다. 이번에 구현한 판처파우스트 3는 그중 빠른 직사를 맡는다. 강화 카드를 고르면 기존 LAW 자리에 들어가고, 남은 탄약도 그대로 이어받는다.

![판처파우스트 3 무기 교체 애니메이션](./assets/05_pzf3_swap.gif)
