---
marp: true
theme: default
paginate: true
---

# ros2_cuda_ipc と upstream native buffer

個人実装と ROS 2 upstream 活動の接続可能性を考える

---

# 何が起きたか

- 必要性から `ros2_cuda_ipc` を独立に実装
- 実装・設計は公開していた
- 普段 ROS Community の議論は追えていなかった
- 後から `rosidl::Buffer` / CUDA backend と類似していることに気づいた

---

# Timeline

- 2025-08: NVIDIA native tensor 構想
- 2025-09: `ros2_cuda_ipc` 初回実装
- 2025-11: native buffer 構想
- 2026-01: 詳細設計投稿
- 2026-03/04: `rosidl::Buffer` / CUDA backend
- 2026-05: Lyrical release

---

# 今日話したいこと

- どの時点なら upstream に接続できたか
- 何を提示すればよかったか
- 趣味時間・断続開発でも関われる形はあるか
