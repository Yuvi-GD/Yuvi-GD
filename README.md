<div align="center">

# Yuvi-GD
**C/C++ & Unreal Engine Programmer**

</div>

<br/>

Building modular gameplay architecture, server-authoritative multiplayer frameworks, and standalone C/C++ runtimes and tools. Focused on data-oriented design, strict module boundaries, and predictable runtime performance across both Unreal Engine productions and independent native software.

<br/>

### Engineering Domains

* **Unreal Engine Gameplay & Editor Tooling**
  Modular C++ systems across UE4 and UE5 covering Gameplay Ability System (GAS), Lyra, Motion Matching (PoseSearch, Motion Warping), Behavior Trees, EQS, Chaos Vehicles, UMG, and custom Slate asset editors.
* **Standalone C/C++ Systems & Native Software**
  Portable runtimes, desktop applications, and engine tooling built around data-oriented ECS, scratch-arena memory management, and graphics abstraction layers (Sokol, SDL3, Diligent Engine, Dear ImGui).
* **Multiplayer & Server Persistence**
  Server-authoritative replication, `FFastArraySerializer` delta serialization, `IsNetRelevantFor` room scoping, Epic Online Services (EOS), embedded C++ HTTP servers, and data persistence with PostgreSQL, SQLite, and Node.js.
* **3D Asset & Production Pipelines**
  Hands-on background in game-ready Blender modeling, rigging/animation workflows, LODs, mipmapping, and draw-call optimization to resolve import and runtime bottlenecks alongside artists.

---

### Technical Stack

**Languages & Build Systems**

![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white) ![CMake](https://img.shields.io/badge/CMake-064F8C?style=for-the-badge&logo=cmake&logoColor=white) ![Meson](https://img.shields.io/badge/Meson-2B2B2B?style=for-the-badge&logo=meson&logoColor=white) ![Ninja](https://img.shields.io/badge/Ninja-171517?style=for-the-badge&logoColor=white)

**Unreal Engine & Multiplayer**

![Unreal Engine 5](https://img.shields.io/badge/Unreal_Engine_5-313131?style=for-the-badge&logo=unrealengine&logoColor=white) ![Blueprints](https://img.shields.io/badge/Blueprints-008FBA?style=for-the-badge&logo=unrealengine&logoColor=white) ![Gameplay Ability System](https://img.shields.io/badge/Gameplay_Ability_System-313131?style=for-the-badge&logo=unrealengine&logoColor=white) ![Lyra](https://img.shields.io/badge/Lyra-313131?style=for-the-badge&logo=unrealengine&logoColor=white) ![Slate and UMG](https://img.shields.io/badge/Slate_and_UMG-008FBA?style=for-the-badge&logo=unrealengine&logoColor=white) ![FastArray Replication](https://img.shields.io/badge/FastArray_Replication-313131?style=for-the-badge&logo=unrealengine&logoColor=white) ![EOS](https://img.shields.io/badge/Epic_Online_Services-313131?style=for-the-badge&logo=epicgames&logoColor=white)

**Systems & Graphics**

![Sokol](https://img.shields.io/badge/Sokol-171517?style=for-the-badge&logoColor=white) ![SDL3](https://img.shields.io/badge/SDL3-171517?style=for-the-badge&logoColor=white) ![EnTT](https://img.shields.io/badge/EnTT-171517?style=for-the-badge&logoColor=white) ![Diligent Engine](https://img.shields.io/badge/Diligent_Engine-171517?style=for-the-badge&logoColor=white) ![Dear ImGui](https://img.shields.io/badge/Dear_ImGui-171517?style=for-the-badge&logoColor=white)

**Backend & Persistence**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)

<br/>

### Connect and Collaboration

[![Portfolio](https://img.shields.io/badge/Website-181717?style=for-the-badge&logo=google-chrome&logoColor=white)](https://yuvi-gd.onrender.com/)&nbsp;&nbsp;[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/yuvi-gd)&nbsp;&nbsp;[![X](https://img.shields.io/badge/X-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Yuvi_GD)&nbsp;&nbsp;[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@Yuvi_GD)


### Support Open Source Development

[![Donate](https://img.shields.io/badge/Donate-PayPal-ff69b4?style=for-the-badge&logo=paypal&logoColor=white)](https://paypal.me/YuviGD)

---

### Unreal Engine Plugins & Multiplayer Infrastructure

> Commercial plugins are published on the **[Fab Marketplace (UV Squares)](https://www.fab.com/sellers/UV%20Squares)**.

<table align="center" cellpadding="15">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://www.fab.com/listings/00f4871b-60c1-49c8-853d-521de837f414">MP_ChatSystem (Fab)</a></h3>
      <p>Server-authoritative room chat plugin for listen and dedicated servers. Uses invisible <code>AInfo</code> room actors, <code>FFastArraySerializer</code> delta updates for send/edit/delete, <code>IsNetRelevantFor</code> subscriber filtering, and paginated server history.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://www.fab.com/listings/b26b2d1c-113c-4239-8504-c03d027fa707">MP_Inventory (Fab)</a></h3>
      <p>Server-authoritative replicated inventory plugin combining <code>FFastArraySerializer</code> dense arrays with a local O(1) <code>IndexTracker</code> for slot-to-array mapping, swap-remove replication in Strict Mode, and <code>PostReplicatedReceive</code> batch synchronization.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/MP_Manager">MP_Manager</a></h3>
      <p>Open-source session and lobby framework wrapping Online Subsystem calls behind a unified interface. Uses a sequential <code>GameMode</code> handshake state machine to prevent ghost players and exposes multicast delegates for UMG.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/MP_Aptos">MP_Aptos</a></h3>
      <p>Blueprint-exposed UE5 plugin wrapping the native Aptos C++ SDK behind an opaque controller module. Handles wallet lifecycle, transfers, and network switching with on-device encrypted mnemonic storage.</p>
    </td>
  </tr>
</table>

---

### Standalone C/C++ Systems & Software

<table align="center" cellpadding="15">
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/Tether">Tether</a></h3>
      <p>Portable ISO C99 UI-ECS engine built on type-specific dense component pools, sparse lookup, and 64-bit generational handles (TUID). Features dirty/volatile invalidation, unified YAML and C authoring with hot reload, and pluggable rendering backends across desktop, mobile, web, embedded devices, and game engines.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/Chitra">Chitra</a></h3>
      <p>Retained-mode C99 2D GPU renderer built on Sokol. Keeps persistent command slots, marks dead geometry for reuse, sorts live items into an index buffer for state-compatible draw-call batching, supports VRAM frame composition, and skips redraws when idle.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/Vinyasa">Vinyasa</a></h3>
      <p>Pure C99 host-owned layout engine for UI frameworks. Reads container rules and child slots to compute layout transforms with zero internal heap ownership, using a scratch arena for temporary allocations.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/3DViewer">3DViewer</a></h3>
      <p>Standalone C++20 OBJ mesh viewer built on Sokol (Direct3D 11, Metal, OpenGL Core) and <code>cglm</code>. Uses <code>sokol-shdc</code> cross-compiled shaders, interleaved position/normal vertex buffers, bounds auto-framing, and orbit/pan/zoom camera controls.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/BinWeb">BinWeb</a></h3>
      <p>C++17 native shell that compiles static web bundles into C++ headers and renders them via the host OS WebView (WebView2, WKWebView, WebKitGTK, Android WebView), producing sub-3MB executables without bundling Chromium or Node.</p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="https://github.com/Yuvi-GD/Rvelent">Rvelent Engine (In Development)</a></h3>
      <p>Modular C++23 3D engine and Dear ImGui editor R&amp;D project. Built around a thin kernel with manifest-driven shared-library add-ons (ABI/trust handshake), SDL3, EnTT, Diligent Engine (D3D12), Jolt Physics, and Tether UI.</p>
    </td>
  </tr>
</table>

---
