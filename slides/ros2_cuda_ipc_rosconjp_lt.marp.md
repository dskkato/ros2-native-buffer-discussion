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
  pre { background: #111827; border: 1px solid #334155; border-radius: 12px; padding: 18px 20px; }
  pre code { color: #e5e7eb; background: transparent; padding: 0; }
  pre code .hljs-keyword,
  pre code .hljs-selector-tag,
  pre code .hljs-literal,
  pre code .hljs-type { color: #ff6b9d; }
  pre code .hljs-title,
  pre code .hljs-title.class_,
  pre code .hljs-title.function_,
  pre code .hljs-built_in { color: #4dd0e1; }
  pre code .hljs-string,
  pre code .hljs-regexp { color: #a7f3d0; }
  pre code .hljs-comment { color: #7ee787; }
  pre code .hljs-variable,
  pre code .hljs-variable.language_ { color: #f8fafc; }
  .project { color: #9ef7ff; font-weight: 700; }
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

# ROS 2のGPUデータを<br>**コピーせずにつなぐ**

<div class="hero">
<span class="project">ros2_cuda_ipc</span> — ROS 2でGPU dataflowをつなぐ
</div>

<div class="foot">ROSCon JP LT / 3 min / github.com/dskkato/ros2_cuda_ipc</div>

<!--
話すこと: 今日は「GPU上のImage/PointCloudをROS 2プロセス間でコピーせず渡す」小さなライブラリを紹介します。ポイントは速いだけでなく、stream同期と寿命管理までROS 2の形に落としたことです。
-->

---

## 前処理とDNN推論を分けたい

<div class="flow">

Camera / LiDAR → 前処理 → <span class="accent">DNN推論</span>

<span class="muted">色変換・歪み補正　　　　　　　 TensorRT / PyTorch</span>

</div>

<div class="card">

### つまずく場所

<div class="flow">

composable nodeに詰める → **giant process**<br>
プロセスを分ける → **CPU copy**

</div>

</div>

<p class="big">pipelineの境界で、<br><span class="accent">GPUデータを止めたくない</span></p>

<!--
話すこと: CameraやLiDARの前処理と、TensorRT / PyTorchでのDNN推論を別プロセスに分けたい。でもcomposable nodeに詰めるとgiant processになり、分けるとCPU copyが必要になります。
-->

---

## やりたいこと: 無駄をなくし、安全に渡す

<div class="flow">

GPU上のまま渡す　→　複数consumerへ配る

<span class="accent">stream同期とbufferの寿命も安全に管理する</span>

</div>

<div class="card">
<ul>
<li>CUDA VMM-FDでGPUメモリを共有</li>
<li>CUDA eventでstreamを同期</li>
<li>shared metadataで寿命を管理</li>
</ul>
</div>

<p class="big">速い共有ではなく、<br><span class="accent">安全なGPU dataflow</span></p>

<!--
話すこと: 目標は共有を速く見せることではなく、不要なコピーをなくし、fan-out、stream同期、bufferの寿命まで安全に扱えるROS 2のデータフローです。
-->

---

## 安全性を保ち、書く量を減らす

Publisher / Subscriberのコードは、これだけ。

<div class="grid">
<div>

### Publisher (C++)

```cpp
GpuBufferManager manager(cfg);
auto block = manager.acquire_for_publish();
if (!block) return;

launch_kernel(block->device_ptr(), stream);

auto desc = block->prepare_publish(stream);
if (!desc) return;
msg.core = *desc;
publisher->publish(msg);
```

</div>
<div>

### Subscriber (C++)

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

## PythonからGPUデータを受け取れる

<div class="grid">
<div>

<div class="flow">

C++ publisher　→　Python consumer

</div>
</div>
<div class="card">

### Pythonでconsume

```python
image = ImageMapper().map(msg)
tensor = torch.from_dlpack(image)
```

Torch / CuPyが指定したstreamへ  
`__dlpack__()`時にlate bind。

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
