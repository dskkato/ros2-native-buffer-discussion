# ROS 2 native buffer discussion: background notes

## 1. Purpose of this document

This document captures the background for preparing a short introductory presentation and facilitating a neutral discussion about the relationship between:

- `ros2_cuda_ipc`, developed independently by Daisuke Kato
- the upstream ROS 2 `rosidl::Buffer` work
- the upstream CUDA buffer backend introduced around ROS 2 Lyrical

The intended meeting is not a post-mortem, design review, or attribution discussion. Its purpose is to use this case as a concrete example for discussing how an independently developed implementation might connect to upstream ROS 2 activities.

The presentation itself is expected to be short, around 15–20 minutes including discussion. This document is intentionally longer and should be treated as background material for later editing.

---

## 2. Core situation

`ros2_cuda_ipc` was started because its author wanted a practical mechanism for sharing GPU memory between ROS 2 processes.

The implementation was developed independently, without awareness of the upstream native buffer work that was taking place around the same period.

Later, after seeing:

1. a ROS Community / Discourse update around January 2026, and
2. information around the ROS 2 Lyrical release in May 2026,

the author recognized that the upstream `rosidl::Buffer` and CUDA backend had converged on a design that was strikingly similar to `ros2_cuda_ipc`.

The similarity is not limited to the general idea of sharing GPU memory. Both designs include several of the same core mechanisms:

- publisher-owned GPU memory pools
- descriptor-based ROS message transport
- subscriber-side import and caching
- CUDA event-based synchronization
- shared reference counting
- deferred buffer reuse
- stale descriptor protection using generation or UID-like values

The key question for the meeting is not whether one implementation copied the other. Public timelines indicate that the implementations were developed largely in parallel.

The more useful question is:

> Under what conditions could an independently developed, hobby-time implementation have connected to the upstream effort?

---

## 3. Author-side context

### 3.1 Motivation

The project was started to solve a concrete technical problem:

- share GPU memory between ROS 2 processes
- avoid copying large image or point-cloud payloads through CPU memory
- correctly handle asynchronous GPU execution
- determine when a publisher-owned buffer is safe to reuse
- explore interoperability with Python, CuPy, PyTorch, TensorRT, and DLPack
- verify what works on x86 discrete GPUs, Jetson Orin, and DRIVE Thor

The project was not initially framed as an upstream ROS 2 proposal.

It was primarily an implementation and learning project driven by practical requirements.

### 3.2 Development style

The project was developed in personal time.

This has several implications:

- development is intermittent
- some periods have rapid progress
- some periods have little or no activity
- continuous review response cannot always be guaranteed
- long-term maintenance cannot be assumed in the same way as company-funded upstream work
- implementation and design notes were public, but active outreach was limited

The repository and design work were publicly visible, but merely publishing a repository does not automatically connect it to upstream maintainers or related community discussions.

### 3.3 Community participation

The author was not regularly following ROS Discourse, ROS Community meetings, or core ROS 2 design discussions.

As a result:

- the August 2025 native tensor proposal was not noticed at the time
- the November 2025 native buffer direction was not noticed at the time
- the upstream effort first became clearly visible to the author around January 2026
- the full extent of the overlap became clear around the Lyrical release

This should not be framed as a personal failure. It is simply an important condition of the case:

> A technically relevant project can be publicly developed while remaining disconnected from the upstream discussion because the developer and the upstream community do not share the same information channels.

---

## 4. Timeline

The following dates are useful for framing the discussion.

### 2025-08-08

NVIDIA published an initial ROS Discourse proposal for a native `rcl::tensor` type.

This proposal discussed accelerator-managed memory as a native ROS concept and considered integration across:

- ROS IDL
- client libraries
- RMW
- runtime-selectable implementations
- CPU fallback

This was related to the later native buffer work, but it was not yet the final `rosidl::Buffer` design.

### 2025-09-13

The first public `ros2_cuda_ipc` implementation commit was made.

Commit summary:

- initial ROS 2 packages for CUDA IPC
- first publicly visible implementation of the independent project

At this point, the author was not aware of the August native tensor proposal.

### 2025-11-06

A more generic native buffer direction was presented publicly.

The upstream direction shifted away from putting tensor semantics directly into ROS core and toward a lower-level, vendor-neutral buffer abstraction.

This is much closer to what later became `rosidl::Buffer`.

The proposal included ideas such as:

- externally managed memory
- vendor-independent buffer abstraction
- CPU backend
- vendor backends such as CUDA or ROCm
- higher-level tensor, image, or point-cloud semantics built above the buffer layer

The author did not see this proposal at the time.

### 2026-01-12

A detailed update on ROS native buffers was published.

This included concepts close to the eventual implementation:

- mapping variable-length fields such as `uint8[]` to a buffer abstraction
- backend plugins
- descriptor serialization
- endpoint capability checks
- optimized transport
- fallback to ordinary CPU serialization

This was one of the first points at which the author became aware of the upstream direction.

### 2026-02-08

A working prototype of native buffers and accelerated memory transport was publicly presented.

The prototype included:

- a generic buffer type
- backend plugins
- descriptor serialization
- endpoint capability discovery
- RMW integration
- CPU or demo backends

CUDA support was still described as under development.

### 2026-03-13

The main `rosidl::Buffer` upstream pull request was opened.

### 2026-03-31

The main `rosidl::Buffer` pull request was merged.

### 2026-04

Related changes were merged and published, including:

- backend registration
- mapping `uint8[]` to `rosidl::Buffer`
- the initial public CUDA backend implementation

### 2026-05-22

ROS 2 Lyrical was released.

The author later encountered `rosidl::Buffer` and the CUDA backend through release-related information.

---

## 5. What was independently similar

The following similarities are important enough to mention, but should not dominate the meeting.

### 5.1 Publisher-side memory ownership

Both implementations use GPU memory owned or managed on the publisher side.

The publisher does not send the full GPU payload through normal ROS serialization.

Instead, it sends information that allows a subscriber to access the existing allocation.

### 5.2 Descriptor transport

Both designs send a compact descriptor through ROS.

The exact fields differ, but the descriptor represents concepts such as:

- memory allocation identity
- publisher or process identity
- device identity
- buffer size
- pool slot or block identity
- synchronization objects
- generation or UID

### 5.3 Subscriber-side import cache

Importing GPU memory or operating-system handles can be expensive.

Both designs cache imported resources so that repeated messages referring to the same underlying allocation do not require a full import operation every time.

### 5.4 CUDA event synchronization

Both designs recognize that CPU object lifetime is not enough to determine when GPU work has completed.

They use CUDA events to express:

- producer completion
- consumer completion
- safe buffer reuse

This is a major design similarity and not merely an API naming coincidence.

### 5.5 Reference counting and deferred reuse

Both designs maintain shared state indicating whether consumers still depend on a publisher-owned buffer.

A buffer can be returned to the pool only after:

- consumer references have been released, and
- asynchronous GPU work has completed

### 5.6 Stale descriptor detection

Pool slots are reused.

Therefore, a late or duplicated message must not accidentally refer to a newer allocation occupying the same slot.

Both implementations use a generation-like or UID-like mechanism to detect stale descriptors.

---

## 6. Important differences

The implementations are similar at the mechanism level but differ significantly in abstraction level and scope.

### 6.1 `ros2_cuda_ipc`

The independent project started from a concrete CUDA IPC use case.

Its focus includes:

- same-host GPU memory sharing
- CUDA IPC and CUDA VMM
- images and point clouds
- typed views
- Python bindings
- DLPack
- CuPy, PyTorch, and TensorRT usage
- practical testing on embedded and desktop NVIDIA platforms

It is an independent ROS 2 library with explicit GPU-oriented message and view types.

### 6.2 Upstream `rosidl::Buffer`

The upstream work targets ROS 2 infrastructure.

Its scope includes:

- integration into generated ROS message types
- vendor-neutral buffer abstractions
- backend plugins
- endpoint compatibility
- RMW integration
- CPU fallback
- support for multiple memory backends
- preserving compatibility with ordinary ROS serialization

The upstream design solves a broader platform problem.

### 6.3 Consequence

The independent implementation could not necessarily have been submitted unchanged as the upstream solution.

Connecting to upstream would probably have required:

- reframing the work as use cases and requirements
- separating CUDA-specific mechanisms from generic buffer semantics
- adapting the implementation to ROSIDL and RMW architecture
- accepting a broader scope than the original project required
- coordinating across several ROS 2 repositories

This distinction is central to a fair discussion.

---

## 7. What the meeting is trying to explore

The meeting should be framed as a neutral case study.

Suggested central question:

> When an individual independently develops something that overlaps with an emerging upstream design, what practical routes exist for connecting the two efforts?

This can be divided into three smaller questions.

### 7.1 At what point could connection have happened?

Possible points include:

- when the independent repository was first published
- when the upstream native tensor proposal appeared
- when the generic native buffer proposal appeared
- when the detailed January 2026 design was published
- when the upstream prototype became available
- only after the independent implementation had enough evidence and benchmarks

The discussion should consider whether a useful connection was realistic at each stage.

### 7.2 What would have been useful to bring upstream?

Possible contributions include:

- a Discourse post introducing the implementation
- a concrete use-case description
- requirements from images, point clouds, and Python users
- Jetson and DRIVE platform findings
- CUDA IPC versus CUDA VMM results
- a proof of concept
- benchmarks
- failure cases
- tests
- a backend implementation
- review comments on the generic design

The goal is to understand the smallest useful contribution, not to assume that the entire project had to become an upstream pull request.

### 7.3 What participation model works for hobby-time contributors?

Questions include:

- Can someone contribute a prototype without committing to long-term maintenance?
- Is it acceptable to contribute requirements and experiments rather than production code?
- Can another maintainer take ownership of an implementation?
- How much continuity is expected during design review?
- Are there small, bounded tasks that intermittent contributors can own?
- Is direct outreach expected, or should public repositories and community posts be enough?
- How can relevant upstream efforts be made discoverable to people who do not regularly follow ROS Discourse?

---

## 8. Neutrality and tone

The discussion should remain neutral.

Preferred framing:

- independent convergence
- parallel development
- information-channel mismatch
- differing scopes
- realistic participation constraints
- lessons for future upstream engagement

Avoid framing such as:

- duplicated effort was wasteful
- the author should have known
- upstream should have discovered the repository
- one side invented the design first
- the implementations are identical
- the independent project became meaningless
- this is a failure analysis

The author does not consider the independent implementation wasted.

It provided value through:

- direct understanding of GPU memory lifetime
- practical CUDA IPC and VMM experiments
- embedded NVIDIA platform validation
- Python and DLPack integration
- image and point-cloud use cases
- concrete evidence that independently led to a similar architecture

---

## 9. Scope boundaries for the short meeting

To avoid the discussion expanding too far, the following topics should be treated as out of scope unless time remains:

- detailed code comparison
- selecting the technically superior implementation
- deciding whether `ros2_cuda_ipc` should continue
- defining a migration plan to upstream
- assigning responsibility for missed communication
- determining who had the idea first
- reviewing every upstream design decision
- debating ROS 2 governance in general

The meeting is not expected to produce a definitive answer.

A useful result would simply be:

- a few plausible connection points
- practical advice for future similar situations
- a better understanding of the barriers faced by intermittent individual contributors

---

## 10. Suggested presentation structure

A minimal presentation can use three slides.

### Slide 1: Why this discussion

Suggested message:

- I independently developed `ros2_cuda_ipc` for a concrete need.
- Later, I found that upstream `rosidl::Buffer` and its CUDA backend had converged on a very similar architecture.
- I would like to discuss whether and how this work could have connected to upstream.

Important note:

> This is not a post-mortem or an attribution discussion.

### Slide 2: Timeline and convergence

Show a simple timeline:

```text
2025-08  Upstream native tensor proposal
2025-09  ros2_cuda_ipc initial implementation
2025-11  Upstream native buffer proposal
2026-01  Detailed native buffer update
2026-03  rosidl::Buffer pull request
2026-04  CUDA backend published
2026-05  ROS 2 Lyrical release
```

Include a short list of common mechanisms:

- publisher-side pool
- descriptor transport
- import cache
- CUDA events
- shared reference counting
- generation / UID protection

### Slide 3: Questions

Suggested questions:

1. At what point could the work realistically have connected to upstream?
2. What would have been the smallest useful contribution?
3. How can an intermittent, hobby-time developer participate sustainably?

---

## 11. Suggested spoken introduction

The following can be used as a base rather than read verbatim.

> I started `ros2_cuda_ipc` in September 2025 because I wanted to experiment with safe GPU-memory sharing between ROS 2 processes. I developed it in my personal time and published both the code and design, but I was not regularly following ROS Community or core design discussions.
>
> Around January 2026, and later through the Lyrical release information, I became aware of the upstream native buffer work. When I compared the implementations, I found that they had independently reached many of the same mechanisms, including publisher-side pools, descriptor transport, imported-resource caching, CUDA-event synchronization, reference counting, and stale-message protection.
>
> I do not see the independent implementation as wasted, and this is not intended as a discussion about who was first or which implementation is better. What I would like to discuss is whether there was a realistic point at which this kind of personal, intermittent development could have connected to upstream, and what form that contribution might have taken.

---

## 12. Candidate questions for ROS JP participants

The participants have experience close to ROS core development, so concrete experience-based questions are likely to work better than abstract governance questions.

Possible prompts:

- If you had seen this repository in September or November 2025, what would you have advised the author to do next?
- Is a Discourse implementation-introduction post usually enough to make relevant maintainers aware?
- At the design-sketch stage, is it useful or disruptive to bring an incomplete implementation?
- Which is more useful upstream: code, requirements, benchmarks, or platform-specific validation?
- Could the CUDA-specific implementation have existed as an experimental backend while the generic abstraction was still being designed?
- What level of review responsiveness is realistically expected from an individual contributor?
- Is there a normal way to state that code is available but long-term maintenance cannot be guaranteed?
- How can contributors discover related work without continuously monitoring every ROS communication channel?

Only two or three of these should be used in the actual meeting.

---

## 13. Possible observations, without turning them into conclusions

The following observations may help guide the discussion.

### Public code is not the same as community participation

Publishing code enables discovery, but discovery is not automatic.

A connection usually requires at least one active action:

- posting to a community forum
- opening an issue
- contacting maintainers
- joining a working-group discussion
- commenting on a related proposal

### Similar requirements often lead to similar mechanisms

The convergence may reflect the problem structure:

- GPU work is asynchronous
- imported handles are expensive
- publisher buffers must be reused
- subscriber lifetime is not equal to GPU completion
- reused slots require stale-message detection

The similarity therefore provides evidence that both designs addressed real constraints correctly.

### Upstream participation would have changed the project

Had the project connected to upstream early, it might have required:

- more abstraction work
- more cross-repository changes
- slower implementation progress
- broader compatibility requirements
- less focus on immediate application-specific experiments

The result might have been more broadly useful, but not necessarily easier or faster for the original developer.

### Independent prototypes can still benefit upstream

Even if they are not directly merged, they can provide:

- validated requirements
- implementation evidence
- architecture comparisons
- platform-specific limitations
- benchmarks
- integration examples
- warnings about failure modes

This may be a realistic contribution model for intermittent developers.

---

## 14. Working assumptions for later slide revisions

When editing the presentation, preserve the following assumptions unless the discussion goal changes:

1. The tone should remain neutral.
2. The meeting is exploratory, not decision-oriented.
3. The presentation should be short.
4. The timeline should use exact dates where practical.
5. Technical similarity should be demonstrated but not overexplained.
6. The main subject is connection to upstream, not code comparison.
7. Personal-time and intermittent development constraints are relevant and should be stated explicitly.
8. The author's lack of regular ROS Community participation is context, not an admission of fault.
9. The independent project produced genuine technical value.
10. No definitive answer is required from the meeting.

---

## 15. Source references to retain

Useful source categories for later verification:

- `dskkato/ros2_cuda_ipc` commit history
- ROS Discourse: native `rcl::tensor` proposal, August 2025
- ROS Discourse: native buffer proposal, November 2025
- ROS Discourse: update on ROS native buffers, January 2026
- ROS Discourse: working prototype announcement, February 2026
- `ros2/rosidl` pull request introducing `rosidl::Buffer`
- `ros2/rosidl_buffer_backends` commit history
- ROS 2 Lyrical release notes and release date

When exact wording matters, source links and commit timestamps should be rechecked before publication.

---

## 16. One-sentence summary

> This is a neutral discussion about how a publicly developed, personal-time implementation that independently converged with an emerging ROS 2 upstream design might have connected to that upstream effort, and what participation model would have been realistic.
