---
title: "FrontLine에 M72 LAW와 판처파우스트 3를 넣었다"
description: "M72 LAW의 발사 연출과 판처파우스트 3의 무기 교체를 구현하고, 피격과 재장전 중 끊기던 동작을 고친 기록."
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
decision_summary: "판처파우스트 3는 슬롯을 새로 만들지 않고, 강화 카드로 기존 LAW 슬롯과 남은 탄약을 이어받도록 했다."
next_actions: []
---

FrontLine에 대전차 무기 두 종을 구현했다. M72 LAW를 쓰다가 강화 카드로 판처파우스트 3를 얻으면, 무기 슬롯의 순서와 남은 탄약은 그대로 유지된다. 바뀌는 건 그 슬롯에서 꺼내 드는 무기와 캐릭터의 동작이다.

![왼쪽은 M72 LAW, 오른쪽은 판처파우스트 3를 어깨에 든 FrontLine 캐릭터](./assets/frontline-law-pzf3.png)

## M72 LAW의 발사 연출

LAW를 발사하면 캐릭터의 발사 동작에 이어 로켓이 지나간 자리에 연기 꼬리가 남는다. 캐릭터와 무기는 픽셀 아트로 그렸고, 움직이는 로켓을 따라가야 하는 연기는 언리얼의 나이아가라로 구현했다. 발사 뒤 떨어지는 빈 관에는 착지음을 따로 연결했다.

![실제 재생 속도로 본 M72 LAW의 발사 애니메이션](./assets/01_law_fire_realspeed.gif)

## 판처파우스트 3로 무기 교체

![판처파우스트 3 무기 교체 애니메이션](./assets/05_pzf3_swap.gif)

판처파우스트 3를 장비한 뒤 직접 플레이해 보니, 평소에는 손에 들려 있던 무기가 피격 순간에 사라졌다. 피격 자세에 무기 그림을 붙일 소켓이 빠져 있었다. 받치는 손을 기준으로 소켓을 연결하고, 머리·상체·하체 피격 동작을 각각 8프레임씩 검사해 무기가 계속 보이는지 확인했다.

재장전 때는 새 탄이 갑자기 나타나고, 버린 관은 바닥에 닿기 전에 멈춘 듯 보였다. 새 탄이 보이는 시점을 세 프레임 앞당기고 빈 관의 충돌 범위를 투명 여백이 아닌 실제 그림 크기에 맞췄다. 수정한 버전에서는 피격 중에도 무기가 보이고, 재장전과 빈 관 낙하가 자연스럽게 이어지는 것을 플레이로 확인했다.
