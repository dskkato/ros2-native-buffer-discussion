---
marp: true
theme: default
paginate: true
size: 16:9
style: |
  section {
    font-family: 'Noto Sans CJK JP', 'Hiragino Sans', 'Yu Gothic', sans-serif;
    background: #0b1020;
    color: #f7f8ff;
    letter-spacing: 0.01em;
  }
  h1 { font-size: 54px; line-height: 1.05; color: #ffffff; }
  h2 { font-size: 38px; color: #9ef7ff; }
  p, li { font-size: 25px; line-height: 1.45; }
  strong { color: #ffd166; }
  code { color: #9ef7ff; background: rgba(255,255,255,.08); border-radius: 6px; padding: 0 6px; }
  .hero { font-size: 31px; color: #dbeafe; }
  .big { font-size: 43px; font-weight: 800; }
  .muted { color: #aab3cf; }
  .grid { display: grid; grid-template-columns: 1fr 1fr; gap: 28px; align-items: center; }
  .card { background: rgba(255,255,255,.08); border: 1px solid rgba(255,255,255,.16); border-radius: 18px; padding: 22px; }
  .flow { font-size: 28px; line-height: 1.65; }
  .accent { color: #5eead4; }
  .warn { color: #ffb4a2; }
  .foot { position: absolute; left: 72px; bottom: 42px; color: #aab3cf; font-size: 21px; }
  .url { font-size: 30px; color: #9ef7ff; }
---

# ROS 2でGPUデータを<br>**プロセス間ゼロコピー**する

<div class="hero">
`ros2_cuda_ipc` — CUDA VMM-FD + ROS 2 message + stream-safe lifetime
</div>

<div class="foot">ROSCon JP LT / 3 min / github.com/dskkato/ros2_cuda_ipc</div>

<!--
話すこと: 今日は「GPU上のImage/PointCloudをROS 2プロセス間でコピーせず渡す」小さなライブラリを紹介します。ポイントは速いだけでなく、stream同期と寿命管理までROS 2の形に落としたことです。
-->

---

## なぜ作ったか

<div class="grid">
<div class="card">

### GPU pipelineの現実

Camera / LiDAR / NN / encode / preview が<br>**別プロセス**で動く

でもGPU bufferを渡すたびに…

</div>
<div class="card">

### つらいところ

- CPU copyしたくない
- serializeしたくない
- fan-outしたい
- stream同期を壊したくない
- 参照中に再利用されたくない

</div>
</div>

<p class="big">欲しいのは「速い共有」ではなく<br><span class="accent">安全に読めるGPUデータフロー</span></p>

<!--
話すこと: GPUメモリを共有するだけならCUDAには機能があります。でもROS 2の実システムで必要なのは、複数consumerへのfan-out、producer/consumer streamの同期、publisher側block再利用の安全性です。
-->

---

## 今のAPI: かなり普通に使える

<div class="grid">
<div>

### Publisher

```cpp
GpuBufferManager manager(cfg);
auto block = manager.acquire_for_publish();

launch_kernel(block->device_ptr(), stream);

auto desc = block->prepare_publish(stream);
msg.core = *desc;
publisher->publish(msg);
```

</div>
<div>

### Subscriber

```cpp
ImageReader reader;

auto image = reader.read(msg, stream);
if (!image) return;

consume(image->read.data<uint8_t>(), stream);
```

</div>
</div>

<div class="foot">coreはuntyped。Image / PointCloud2はtyped packageへ分離。</div>

<!--
話すこと: Publisherはブロックを予約してGPU workを投げ、最後にdescriptorを作ってROS messageに入れます。SubscriberはImageReaderでstreamにbindされたImageReadHandleを受け取ります。coreはBufferCore/ReadHandleだけを扱うので、ImageやPointCloud2は上の層です。
-->

---

## 中身: 速さより先に寿命を設計した

<div class="flow">

**Publisher**  
`GpuBufferManager` → `PublishBlock` → `BufferCore`

**Subscriber**  
`BufferMapper` → `ReadHandle` → `ImageReadHandle / PointCloud2ReadHandle`

**Python / DLPack**  
`ImageMapper` → `DLPackImage` → `__dlpack__(consumer stream)` → Torch / CuPy

</div>

<div class="grid">
<div class="card">

### Safety
`uid` + shared metadata refcount<br>でstale readを防ぐ

</div>
<div class="card">

### Synchronization
producer ready eventを<br>consumer streamへwait

</div>
</div>

<!--
話すこと: CUDA VMM-FDでallocationをimportし、blockごとのshared metadataでUIDとrefcountを管理します。SubscriberはReadHandleを持っている間だけread leaseを保持します。DLPackはconsumer frameworkがstreamを決めるので、__dlpack__でlate bindします。
-->

---

# 試してほしいです

<div class="grid">
<div>

### できること

- multi-process GPU image fan-out
- C++ subscriber typed API
- Python Torch / CuPy zero-copy via DLPack
- VMM-FD based GPU memory sharing

</div>
<div class="card">

### 募集中

- Perception / roboticsでの実利用例
- TensorRT / ONNX Runtime連携の要求
- stale lease / crash recoveryへの意見
- API名へのツッコミ

</div>
</div>

<p class="url">github.com/dskkato/ros2_cuda_ipc</p>

<p class="big">GPU-nativeなROS 2 dataflowを<br><span class="accent">一緒に育てたい</span></p>

<!--
話すこと: まだ実験的ですが、APIとownershipはかなり整理できました。ROS 2でGPU-nativeなデータフローを作りたい方、ぜひIssueや実利用のフィードバックをください。
-->
