<!-- ========================================================= -->
<!--                    SYNTAX // HEADER                       -->
<!-- ========================================================= -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0a0a0a,50:660000,100:dc143c&height=220&section=header&text=SYNTAX&fontSize=76&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=0x00%20%7C%20GAME%20INTERNALS%20%7C%20REVERSE%20ENGINEERING%20%7C%20MALWARE%20RESEARCH&descAlignY=63&descSize=13&descColor=e5e5e5" width="100%" />
</p>

<!-- ANIMATED TERMINAL TYPING -->
<p align="center">
  <a href="https://github.com/official-jahid">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=18&duration=3200&pause=1000&color=DC143C&center=true&vCenter=true&width=800&height=45&lines=%5B0xSYNTAX%5D+Attaching+to+process+memory...;Game+Internals+%7C+Memory+Hooking+%7C+Binary+Analysis;Open-Source+Malware+Testing+%26+Offensive+Tooling;System+tumhara+hoga%2C+par+rules+humare+SYNTAX+se+chalte+hain." alt="Typing SVG" />
  </a>
</p>

<!-- STATUS & METRIC BADGES -->
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=official-jahid&label=TARGETS+SCANNED&color=b91c1c&style=for-the-badge" alt="Profile Views" />
  <img src="https://img.shields.io/badge/STATUS-INJECTED-dc143c?style=for-the-badge&logo=windows-terminal&logoColor=white" alt="Status" />
  <img src="https://img.shields.io/badge/ARCH-x64%20%2F%20ARM64-141414?style=for-the-badge&logo=intel&logoColor=dc143c" alt="Arch" />
  <img src="https://img.shields.io/badge/FOCUS-LOW--LEVEL%20%26%20RE-141414?style=for-the-badge&logo=hackthebox&logoColor=dc143c" alt="Focus" />
</p>

<br/>

<!-- ========================================================= -->
<!--                  0x01 // IDENTITY DUMP                    -->
<!-- ========================================================= -->
<h2 align="center"><code>[ 0x01 ] // SYSTEM_IDENTITY</code></h2>

```cpp
// syntax_profile.hpp — Read-Only Memory Dump
#pragma once
#include <internals.h>

struct Operator {
    const char* alias       = "The SYNTAX";
    const char* handle      = "@official-jahid";
    const char* motto       = "Tum sirf screen dekhte ho, hum memory ke andar ka sach padhte hain.";
    const char* environment = "Windows Internals (User/Kernel) & Android/Emulator (ADB/IL2CPP)";

    const char* core_ops[4] = {
        "Game Internals, Memory Manipulation & Overlay Engineering",
        "Static & Dynamic Reverse Engineering (AOB / Offsets / Binaries)",
        "Malware Analysis, Behavioral Testing & Sandbox Tooling",
        "Anti-Cheat Research, Hooking Frameworks & Detection Analysis"
    };

    bool rules_followed     = false;
    bool open_source        = true;
};
