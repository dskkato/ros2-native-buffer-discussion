# rosidl::Bufferの極意

## 自己紹介

加藤大典です。
本日はrosidl::Bufferの極意、というほどでもないのですが、ROS 2の最新機能の一つであるrosidl::Bufferの使い方を紹介したいと思います。

## なぜ私が？

遡ること1年ほど前、ROS 2にいつまでたってもCUDA memoryのプロセスまたぎができないことにしびれを切らして、自作を始めた。仕事がらでもよく話題になっているもので、原理的にはCUDA-IPCを使えばできることはわかっていた。

原理的にできることはわかっていたが、いざこれを作ってみると想像以上に難しい問題が出てきた。

- resource管理どうするの？
  - 使用中はまだしも、DDSのmessage queueに溜まってる状態をどう表現する？
- CUDA streamで実現していた同期はどうするの？
  - CUDA eventが必要なことを後からしる
- いつ再利用していいの？
  - 毎回cudaMallocなんて呼びたくないけど、subscriberが読んでいる途中に書き換えても行けない
  - read/writeの排他制御がいりそう

幸い、この時期は(今から見てだが)そこそこ使えるAI modelが出てきていたので、子育ての合間を縫って自作していた。

## 完成したライブラリはいずこへ？

時を同じくして、ROS 2の本体にTensorのnative supportに関する提案がNVIDIAから提出されていた。この提案が後のrosidl::Bufferの原型となっていくのだが、当時はROS 2のPMCの存在もよく知らず独自に進めていた。

育児・仕事の合間のサイドプロジェクトとして進めていたので、停滞期もありつつ、ようやく完成・・・と言えるところが出る直前にrosidl::BufferがLyricalに入ったよ、というのがLyricalのRelease noteに出ているのが目に止まった。そのファーストターゲットがCUDAであること、ROS 2のeco systemともうまく連携できるように設計・実装されているらしい。

というわけど、私が作ったものの出番はなくなった。でも、そのおかげで苦労した問題がROS 2ではどう解かれているのかはわかる。

今日はその経験を使って、Bufferが何を引き受け、使う側に何が残るのかを見ていきます。

## ros Japan dev会議での相談

ちょうどいいタイミングで、ROS Con Japanの前夜祭イベントで相談する機会があった。

ここでは深入りはしなかったが、せっかく作ったものだしフィードバックもらえらたとは思っていた。

このアタリで、藤田さん、高瀬さんを始めいくつかアドバイスを頂いてDiscourseでワチャワチャ騒ぎ始めた。

騒ぐ前にもrosidl::Bufferのcuda backendはかなり読んでいた。自分が直面した問題を対処している点はとても良く似ていた。何が似ていたかというと

- pub/subのresourceのlifecycleの管理
  - read/writeのRAII styleはもっとキレイにまとめていた
- buffer poolの作り方
- descriptorの作成内容
- 使っているCUDA API

そんなに選択肢もないので、収斂進化という程でもないが、とにかくROS 2のeco systemにうまく統合している点は特に素晴らしかった。私のは、例えばrosbagにはdescriptorしか記録できないが、Lyricalの中ではbufferの中身を記録できるようなfallbackの仕組みも入っていた（ただし、実装の仕方が最適かはまだ議論の余地が多分にある）。

## そろそろ本題

このセッションでは、以上のような経験を踏まえて

**座学**
- rosidl::Bufferが解きたい問題
- rosidl::Bufferの設計・アプローチ
  - ROS 2が提供するものと、vendorが提供するものの境界
- vendorのextension pointの場所
  - 自分でも作れるよ

**実践**
- v4l2での利用例
  - 30 Hzでも安定して通信できる
  - Pythonでの受信でも安定して通信できる
- 発展形：CUDAの利用例・nsysでのプロファイリング
  - 現在のmemory poolの課題もありそう
    - どう対処するか、拡張するか

memo: 流れの作り方が座学的になると、退屈してしまう。デモを最初に持ってきても何が起きているかわかりにくい。ので、ストーリーが悩ましい。

-----

ここではrosidl::Bufferが導入された背景を説明する。

tensorを導入しようとしたところ、もう少し汎用的なbufferというものが導入された。

[Update on ROS native buffers](https://discourse.openrobotics.org/t/update-on-ros-native-buffers/51771)


```msg
uint8[] data         # Actual point data, size is (row_step*height)
```

```c++
std::vector<uint8_t> data;
```

![](./ROS2%20Native%20Buffer%20Type-Message%20Serialization%20Flow.drawio.jpg)

もともとのvectorの機能を極力そのままにすることで、互換性を維持しつつ、実装を１段抽象化したBuffer/BufferImplが導入された。

このおかげで、Bufferの実装をユーザー側で差し替えられるようになった。

## Hardware

もともとの同期はこの絵が良く示している。

<div align="center"><a class="reference internal image-reference" href="https://media.githubusercontent.com/media/NVIDIA-ISAAC-ROS/.github/release-5.0/resources/isaac_ros_docs/repositories_and_packages/isaac_ros_nitros/image5-1.gif/"><img alt="image" src="https://media.githubusercontent.com/media/NVIDIA-ISAAC-ROS/.github/release-5.0/resources/isaac_ros_docs/repositories_and_packages/isaac_ros_nitros/image5-1.gif/" width="600px"/></a></div>

![](https://us1.discourse-cdn.com/flex022/uploads/ros/original/2X/7/751f37f9a2af4a44ff5af8394687bf0dac563f13.gif)

ノードの境界の制約として、毎回DDS/CDRへのserializeが発生する。

これを回避する方法として、intra-process communicationによるzero-copyが古くからサポートされていた。一方、この時点ではros msgしかzero-copyをサポートできていなかった。例えば、opencvのcv::Matをそのままmessageとして載せるような使い方はできない。

この点を克服したのが、Humbleのときに導入されたTypeAdaptationである。例えば、cv::MatやCUDAのメモリーをserializeせずに他のノードの渡せるようになった。これは、intra-process communicationの延長にあるため、同一processに各ノードがlaunchされていることを前提としている。

intra-processの延長にあるため、制約として

- 同一のprocessのlaunchする必要がある
- C++しかサポートできない

という問題がある。

## zero-copyと制約

古くから効率的なmessage passingに効率的な実装の導入がここ見てきた。主にDDSの性能と言ってもいいかもしれない（単一のSoCに限定した場合）。

- FastDDSによるshm based communication
- CycloneDDS + iceoryxによるshm based communication

ただし、これらのzero-copyの機能は固定長の配列、つまり事前にmemory上のmessage sizeが分かっている型しか対応できない。ROS msgにも配列の上限を定める記述方法はあるが、現在の実装ではstd::vectorを継承しており、allocatorを差し替えることは想定されていない。

この制約の下で、zero-copyを利用するための試みとして、事前に固定長messageを定義するアプローチも試されている。

https://github.com/ZhenshengLee/ros2_shm_msgs

つまり、sensor_msgs/Imageやsensor_msgs/PointCloud2を効率的に送るということに関しては、今もまだROS 2ではうまく解決できていない課題であった。

## rosidl::Bufferが目指したもの

これらの背景の下で導入されたのをrosidl::Buffer (後付けの理由もたぶん混ざっているけど)、と捉えると、

- std::vectorの制約を緩和できる
- 複数言語でもzero-copyを実現できる
- 何ならHardware memoryも送れる

というものを目指したものと言える。

### プロセスをまたぐ、というのが一つの課題

通常のプロセスはPOSIX環境においてはメモリー空間が分離されており、単純にメモリーのアドレスを交換すれば済む、という話にはならない。

また、CUDAを例に考えても解くべき問題はまだある

- device memoryをどう渡すか、共有するか
- 同期をどう扱うか
  - 通常であれば、同一streamに乗せればasync taskでも順序保証できるが、プロセスをまたぐときはどうする？
  - 本当の非同期処理

これらは、Hardwareの性質というよりそれを利用するdriver and/or SDKがサポートしているかに依存する。幸い、現代の実装ではこれらはなんとかなりそうな環境が整いつつあった。

### memoryを共有することの課題

もう一つ、memory空間を共有すると、それらのプロセスの排他処理をどう保証するか、という問題もある。

## rosidl::Bufferが提供するものと提供しないもの

ここまでで、一般的な問題設定に触れながらmemoryを共有するというのが、それ自身がプログラミング的にも難しい問題を扱おうとしていることが少し感じてもらえたのではなかろうか。

このような難しい問題に対するROS 2の方針について整理する。

### rosidl::Bufferが提供するものはインターフェイスのみ

ros本体にhardwareへの依存を入れたくはないので、本体はインターフェイスの定義と過去の互換性に関するベース実装のみにとどめている。

つまり、rosidl::Bufferの具体的な実装はユーザーが差し替えられるようにしている。差し替える、というのは具体的にはrmwを差し替える、もしくはrvizのpluginを実装する、とかそういうことである。つまり、ユーザー側がpluginを指定すれば、そこに特殊化したbufferを使えるようになるわけである。とても拡張性がありそうでよい。

### messageの役割

例えばCUDA memoryをmessageに載せることは、やはりできない。その代わりに、device memoryにアクセスするのに必要な情報をmessageに載せる方法が取られている。これがdescriptorである。

特殊化したrosidl::Bufferをpublisher/subscriberがどちらも受け入れられる場合、そのdescriptorのみを伝えることで、例えば大きなdataのserializeを避けることができる（zeroではないが、小さく抑えられる）。messageサイズは、ROSのcommunication latencyにも大きく関わっているため、これは大変ありがたい話である。

### pluginの役割

さて、descriptorとだけ聞いてもピンと来ないかもしれない。

比較的馴染みのある共有メモリの話を例に考える。

共有メモリーの場合、messageを置く場所に関する情報を伝える必要がある。例えば、以下のものを載せておき、mmapでmappingすればpublisherとsubscriberで同じメモリーを参照できそうである。

```msg
string shm_path
```

逆にsubscriberはこのshm_pathからdata領域を構築する必要がある。これはpluginごとに必要な情報が異なり、役割も異なるがユーザーに対してメモリーアクセス準備するところまではpluginの責務である。ROSは仕組みしか提供してくれない。

また、これをCUDAまで発展させると同期に関しての保証も必要である。これはCUDA buffer backendが基本的な仕組みを提供してくれている。また、同期を保証できないような使い方ができないように慎重に実装されている。

## 実装に使ってみようか

### CUDA IPCの実演

## plugin libraryの読み方

### V4L2の実演
