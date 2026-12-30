---
layout: default
title: Мой мини-сайт
---

# Добро пожаловать
Это мой первый сайт на GitHub Pages.


```mermaid
flowchart TD
    classDef star fill:#FFD700,stroke:#DAA520,color:#000,font-size:24px
    classDef branch fill:#228B22,stroke:#006400,color:#fff,font-size:18px
    classDef toy fill:#FF0000,stroke:#8B0000,color:#fff
    classDef trunk fill:#8B4513,stroke:#5C2E0A,color:#fff,font-size:18px

    S["⭐"]:::star
    B1["🎄"]:::branch
    B2["🎄 🎄"]:::branch
    B3["🎄 🎄 🎄"]:::branch
    B4["🎄 🎄 🎄 🎄"]:::branch
    B5["🎄 🎄 🎄 🎄 🎄"]:::branch
    T["🪵"]:::trunk

    S --> B1
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5
    B5 --> T

    T1(("🔴")):::toy
    T2(("🔵")):::toy
    T3(("🟡")):::toy
    T4(("🟣")):::toy

    B2 --> T1
    B3 --> T2
    B4 --> T3
    B4 --> T4

```
