---
marp: true
theme: default
paginate: true
--------------

<!-- _class: lead -->

<!-- _paginate: false -->
<style scoped>
section {
  display: flex;
  flex-direction: column;
  justify-content: center;
  text-align: center;
}
</style>

# ros2_cuda_ipc と upstream native buffer

## 個人実装から ROS 2 upstream への関わり方を考える

<br>

## 加藤 大典

ROS Japan Dev会議 · 筑波大学
2026年8月3日

---

# 簡単な自己紹介

自動運転関連のソフトウェア開発に従事

- 前職で ROS に初めて本格的に触れる
  - ROS Melodic → ROS Noetic
  - ROS Noetic → ROS 2 Humble
- クロスコンパイル環境のメンテナンス
  - DRIVE AGX Xavier → DRIVE AGX Orin
  - CUDA、TensorRT、ONNX surgery がお友達
- ~~colcon が嫌いで全部 CMake 化したり~~

現職のでも似たようなことをやっている

---

# 背景にあった問題意識

カメラデータは年々重くなっている

- 高解像度化 → 3M / 8M pixels
- マルチカメラ化 → 6台以上のカメラ
- 画像のコピーコストを無視できない

一方で、実際の開発環境には制約がある

- 複数のハードウェア・CUDA・ROS環境をサポートしたい
- Sensor driver を perception stack の構成に強く依存させたくない
  - Composable Node + Type Adaptation による zero-copy は同一プロセスが前提

> プロセスをまたいで GPU データを zero-copy で共有したい

---

# 何が起きたか

- この問題意識から [`ros2_cuda_ipc`](https://github.com/dskkato/ros2_cuda_ipc) で PoC 実装開始
- 個人の時間で断続的に開発
- 実装と設計は GitHub で公開
- 普段は ROS Community の議論を継続的に追えていなかった
- 後から `rosidl::Buffer` / CUDA backend と設計が大きく重なることに気づいた

---

# Timeline - 独立した開発の開始 in 2025

- 2025-08: [NVIDIA が native tensor 構想を公開](https://discourse.openrobotics.org/t/native-rcl-tensor-type/49497)
- 2025-09: [`ros2_cuda_ipc` の初回実装を公開](https://github.com/dskkato/ros2_cuda_ipc/commit/eb107b501996d1432f191022686bd832739a6f7b) / [v0.1.0 は 2026-01 にリリース](https://github.com/dskkato/ros2_cuda_ipc/releases/tag/v0.1.0)
- 2025-11: [汎用的な native buffer 構想を公開](https://discourse.openrobotics.org/t/native-buffer-type/50862)

---

# Timeline - Working Group が発足していた in 2026

- 2026-01:
  - [native buffer の詳細設計を公開](https://discourse.openrobotics.org/t/update-on-ros-native-buffers/51771)
  - [Accelerated Memory Transport Working Group を ROS PMC が承認](https://discourse.openrobotics.org/t/accelerated-memory-transport-working-group-announcement/52357)
- 2026-02:
  - [Working Group が活動開始](https://discourse.openrobotics.org/t/meeting-summary-for-accelerated-transport-working-group-02-11-2026/52671)
  - [native buffer / accelerated transport の prototype を公開](https://discourse.openrobotics.org/t/working-prototype-of-native-buffers-accelerated-memory-transport/52399)
- 2026-03: [`rosidl::Buffer` が upstream に統合](https://github.com/ros2/rosidl/pull/941)
- 2026-04: [CUDA backend の公開実装](https://github.com/ros2/rosidl_buffer_backends)
- 2026-05: [ROS 2 Lyrical release](https://docs.ros.org/en/lyrical/Releases/Release-Lyrical-Luth.html)

この期間、ROS Japan Dev の会議にも何度か参加していた

---

# 今日話したいこと

- どの時点なら upstream の活動に関われたか
- 何を、どのような場で提示すればよかったか
- 個人の時間で断続的に開発する場合、どのような関わり方が現実的か

---

# 参考資料

- [`ros2_cuda_ipc`](https://github.com/dskkato/ros2_cuda_ipc)
  - 今回の個人実装
- [Accelerated Memory Transport Working Group](https://discourse.openrobotics.org/t/accelerated-memory-transport-working-group-announcement/52357)
- [`rosidl`](https://github.com/ros2/rosidl)
  - `rosidl::Buffer` と backend interface の定義場所
- [`rosidl_buffer_backends`](https://github.com/ros2/rosidl_buffer_backends)
  - ROS 2 org で管理されている backend 実装 repository
  - 現時点では CUDA backend と Tensor / PyTorch 関連の実装が中心
- [`rosidl_buffer_backends_tutorials`](https://github.com/ros2/rosidl_buffer_backends_tutorials)
  - `rosidl::Buffer` と backend の利用例・tutorial
- [ros2_cuda_ipc と upstream native buffer](https://github.com/dskkato/ros2-native-buffer-discussion)
  - 今日の資料置き場
