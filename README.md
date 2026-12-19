<p align="center">
  <img src="assets/banner.svg" alt="Awesome Edge Serverless Compute Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Serverless-Compute/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Edge-Serverless-Compute?style=flat-square&logo=github" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Serverless-Compute/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Edge-Serverless-Compute?style=flat-square&logo=github" alt="GitHub Forks" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Edge-Serverless-Compute/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ⚡ Awesome Edge Serverless Compute

**Curated List of Edge Serverless Compute SaaS Platforms & Open-Source GitHub Projects**  
*Focused on V8 & WebAssembly (Wasm) Isolate Runtimes, Serverless FaaS Platforms, MicroVM Scale-to-Zero Compute, Edge Frameworks & Local Worker Simulators*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Serverless Compute**. These runtimes and platforms execute event-driven functions, HTTP middleware, AI inference workloads, and stateful microservices across globally distributed edge PoPs and cloud regions—eliminating cold starts via lightweight V8 isolates, WebAssembly (Wasm) sandboxes, and Firecracker microVMs while scaling automatically from zero to millions of concurrent requests.

Whether you are building low-latency APIs, globally distributed web apps, or self-hosted Function-as-a-Service (FaaS) infrastructure, this guide helps serverless architects, edge developers, and platform engineers compare pricing, free tiers, company scale, and open-source adoption.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚠️ Disclaimer](#️-disclaimer)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Edge & Serverless Computing** market is estimated at **$25B–$35B+ in 2026** (growing at ~20–25% CAGR), fueled by AI agent sandboxes, real-time personalization, and zero-cold-start web workloads. The market is **moderately concentrated at the hyperscaler/CDN top** (AWS, Google Cloud, Cloudflare), while **moderately fragmented across specialized developer platforms and AI compute clouds** (Modal, Vercel, Netlify, Fly.io, Deno) rather than winner-take-all.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google Cloud Run](https://google.com)** | Fully managed serverless container platform running stateless HTTP and event-driven services with rapid scale-to-zero, GPU support, and multi-region deployment. | Pay-as-you-go: $0.00002400/vCPU-sec, $0.00000250/GiB-sec, $0.40/million requests | **Always Free:** 2M requests/mo, 180,000 vCPU-sec/mo, 360,000 GiB-sec/mo, 1 GB North America egress/mo (plus $300/90-day new customer trial) | ~$2T+ market cap / ~$350B+ annual revenue (Alphabet) |
| **[AWS Lambda & Lambda@Edge](https://amazon.com)** | Industry-standard event-driven serverless compute service executing code across AWS regions and CloudFront edge locations with automatic concurrency scaling and pay-per-millisecond billing. | Pay-as-you-go: $0.20/million requests + $0.0000166667/GB-sec (x86) | **Always Free:** 1M requests/mo, 400,000 GB-sec compute/mo, 100 GB HTTP response streaming/mo, 512 MB `/tmp` storage | ~$2T+ market cap / ~$638B+ annual revenue (Amazon) |
| **[Cloudflare Workers](https://cloudflare.com)** | Global serverless edge compute platform running JavaScript, TypeScript, Python, and WebAssembly inside V8 isolates across 300+ cities with zero cold starts, Durable Objects, and D1/KV/R2 bindings. | **Workers Paid:** $5/mo (includes 10M requests & 30M CPU ms/mo) | **Free Forever:** 100,000 requests/day, 10 ms CPU time/request, 128 MB memory/request, 50 subrequests/request | ~$40B+ market cap / ~$1.6B+ annual revenue (Cloudflare) |
| **[Modal](https://modal.com)** | Serverless Python cloud runtime allowing developers to run high-concurrency CPU/GPU functions, scheduled jobs, and AI inference endpoints in milliseconds via simple code decorators. | Pay-per-second: $0.0000131/CPU core-sec, $0.00000222/GiB-sec | **Starter (Free):** $30/mo free compute credits, 3 workspace seats, up to 10 concurrent GPUs, 1 TiB/mo egress, 5 crons | $15.75B valuation / $1B+ ARR (Modal Labs) |
| **[Vercel Edge Functions & Fluid Compute](https://vercel.com)** | Serverless and edge compute layer enabling dynamic request routing, streaming SSR, geolocation personalization, and low-latency API execution close to end users. | **Pro:** $20/user/mo (includes $20/mo usage credit; $0.60/M invocations after) | **Hobby (Free, non-commercial):** 1M invocations/mo, 4 active CPU-hours/mo, 360 GB-hours memory/mo, 300s max duration | $9.3B valuation / ~$340M–$700M ARR (Vercel) |
| **[Netlify Edge Functions](https://netlify.com)** | Deno-powered serverless runtime integrated into Netlify's global edge network for modifying HTTP requests/responses, A/B testing, and localized content delivery. | **Pro:** $19/member/mo (credit-based usage; 10 credits/GB-hour compute) | **Free Forever:** 300 credits/mo (hard cap), 50 ms CPU time/request, 512 MB memory, 20 MB bundle size | ~$2B valuation / ~$130M ARR (Netlify) |
| **[Fastly Compute](https://fastly.com)** | WebAssembly-powered serverless edge computing environment executing compiled Rust, Go, JavaScript, and C++ applications across Fastly's high-speed global edge network. | Pay-as-you-go: $0.50/million requests + $0.000033/GB-sec (after free tier) | **Free Developer Tier:** 10M Compute requests/mo, 100 GB CDN bandwidth/mo, 50 ms CPU time/request, 128 MB heap | ~$1B+ market cap / ~$540M+ annual revenue (Fastly) |
| **[Fly.io (Fly Machines)](https://fly.io)** | Distributed application platform launching fast-booting Firecracker microVMs on demand across 30+ global regions with automatic scale-to-zero and Anycast routing. | Pay-as-you-go: ~$2.19/mo for 1 shared-CPU-1x (256 MB RAM) running 24/7 | **Free Plan:** $5/mo recurring credit (with card) or $1/7-day trial (no card, 5-min auto-stop); max 3 shared-CPU Machines, 5 GB/volume | ~$467M valuation / ~$11.2M+ est. revenue (Fly.io) |
| **[Deno Deploy](https://deno.com)** | Globally distributed serverless JavaScript and TypeScript isolate runtime built on Deno offering sub-millisecond cold starts, built-in Deno KV, queues, and native Web Standard APIs. | **Pro:** $20/mo (includes higher request, CPU, and bandwidth quotas) | **Free Forever:** 1M inbound requests/mo, 20 GiB egress/mo, 10 CPU hours/mo, 150 GiB-hours memory/mo, 5 custom domains | ~$100M–$125M est. valuation / $26M raised (Deno Land) |
| **[Val Town](https://val.town)** | Social, browser-native serverless JavaScript/TypeScript platform for writing, hosting, scheduling, and chaining lightweight HTTP endpoints, cron jobs, and email handlers instantly. | **Pro:** $10/mo (Business: $100/mo) | **Free Forever:** 100,000 runs/day, 1-min execution timeout, 15-min min cron interval, 2,500 public/unlisted vals, 3-day logs *(Note: winding down Jan 2027)* | $5.5M seed raised (Val Town) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub_Stars (descending):*

- **[Deno (`denoland/deno`)](https://github.com/denoland/deno)** [![GitHub_Stars](https://img.shields.io/github/stars/denoland/deno?style=social&color=white)](https://github.com/denoland/deno/stargazers)  
  Modern, secure open-source JavaScript and TypeScript runtime featuring Web Standard APIs, fine-grained permission sandboxing, and self-hostable serverless execution.

- **[Bun (`oven-sh/bun`)](https://github.com/oven-sh/bun)** [![GitHub_Stars](https://img.shields.io/github/stars/oven-sh/bun?style=social&color=white)](https://github.com/oven-sh/bun/stargazers)  
  All-in-one high-speed JavaScript/TypeScript runtime engineered with JavaScriptCore for rapid cold starts, native HTTP serving, and low memory usage in serverless containers.

- **[LocalStack (`localstack/localstack`)](https://github.com/localstack/localstack)** [![GitHub_Stars](https://img.shields.io/github/stars/localstack/localstack?style=social&color=white)](https://github.com/localstack/localstack/stargazers)  
  Comprehensive open-source cloud service emulator allowing developers to run and test AWS Lambda, API Gateway, SQS, and DynamoDB serverless architectures completely offline.

- **[Firecracker (`firecracker-microvm/firecracker`)](https://github.com/firecracker-microvm/firecracker)** [![GitHub_Stars](https://img.shields.io/github/stars/firecracker-microvm/firecracker?style=social&color=white)](https://github.com/firecracker-microvm/firecracker/stargazers)  
  Open-source Virtual Machine Monitor (VMM) written in Rust purpose-built for creating secure, multi-tenant serverless microVMs in milliseconds—powering AWS Lambda and Fly.io.

- **[Hono (`honojs/hono`)](https://github.com/honojs/hono)** [![GitHub_Stars](https://img.shields.io/github/stars/honojs/hono?style=social&color=white)](https://github.com/honojs/hono/stargazers)  
  Ultrafast, lightweight, Web Standards-based open-source web framework built specifically for edge serverless runtimes (Cloudflare Workers, Deno, Bun, Fastly Compute, AWS Lambda).

- **[SST (`sst/sst`)](https://github.com/sst/sst)** [![GitHub_Stars](https://img.shields.io/github/stars/sst/sst?style=social&color=white)](https://github.com/sst/sst/stargazers)  
  Open-source framework for building full-stack serverless and edge applications with live Lambda/worker debugging and infrastructure-as-code.

- **[OpenFaaS (`openfaas/faas`)](https://github.com/openfaas/faas)** [![GitHub_Stars](https://img.shields.io/github/stars/openfaas/faas?style=social&color=white)](https://github.com/openfaas/faas/stargazers)  
  Popular open-source serverless functions framework making it simple to package and deploy event-driven functions and microservices onto Kubernetes and edge clusters with auto-scaling.

- **[Wasmer (`wasmerio/wasmer`)](https://github.com/wasmerio/wasmer)** [![GitHub_Stars](https://img.shields.io/github/stars/wasmerio/wasmer?style=social&color=white)](https://github.com/wasmerio/wasmer/stargazers)  
  Fast, universal WebAssembly runtime and package manager enabling portable serverless containers and edge compute workloads across any OS or architecture.

- **[Wasmtime (`bytecodealliance/wasmtime`)](https://github.com/bytecodealliance/wasmtime)** [![GitHub_Stars](https://img.shields.io/github/stars/bytecodealliance/wasmtime?style=social&color=white)](https://github.com/bytecodealliance/wasmtime/stargazers)  
  Fast, secure, standards-compliant open-source runtime for WebAssembly and WASI, serving as the foundational execution sandbox for modern Wasm edge platforms (including Fastly Compute).

- **[Nitro (`unjs/nitro`)](https://github.com/unjs/nitro)** [![GitHub_Stars](https://img.shields.io/github/stars/unjs/nitro?style=social&color=white)](https://github.com/unjs/nitro/stargazers)  
  Universal open-source server toolkit compiling TypeScript APIs and full-stack SSR apps into zero-config bundles for any edge worker, serverless function, or Node/Bun runtime.

- **[WasmEdge (`WasmEdge/WasmEdge`)](https://github.com/WasmEdge/WasmEdge)** [![GitHub_Stars](https://img.shields.io/github/stars/WasmEdge/WasmEdge?style=social&color=white)](https://github.com/WasmEdge/WasmEdge/stargazers)  
  CNCF lightweight, high-performance WebAssembly runtime optimized for cloud-native serverless functions, edge microservices, and sandboxed AI inference.

- **[KEDA (`kedacore/keda`)](https://github.com/kedacore/keda)** [![GitHub_Stars](https://img.shields.io/github/stars/kedacore/keda?style=social&color=white)](https://github.com/kedacore/keda/stargazers)  
  CNCF graduated autoscaler enabling scale-to-zero (`0 -> N`) for containerized serverless workers driven by HTTP traffic, Kafka, Redis, or SQS queues.

- **[workerd (`cloudflare/workerd`)](https://github.com/cloudflare/workerd)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/workerd?style=social&color=white)](https://github.com/cloudflare/workerd/stargazers)  
  Flagship open-source JavaScript and WebAssembly serverless runtime powering Cloudflare Workers, enabling developers to self-host multi-tenant V8 isolate compute anywhere.

- **[Kata Containers (`kata-containers/kata-containers`)](https://github.com/kata-containers/kata-containers)** [![GitHub_Stars](https://img.shields.io/github/stars/kata-containers/kata-containers?style=social&color=white)](https://github.com/kata-containers/kata-containers/stargazers)  
  Open-source container runtime utilizing lightweight hardware-virtualized microVMs to give untrusted serverless workloads strong kernel-level isolation.

- **[Fission (`fission/fission`)](https://github.com/fission/fission)** [![GitHub_Stars](https://img.shields.io/github/stars/fission/fission?style=social&color=white)](https://github.com/fission/fission/stargazers)  
  Fast, open-source serverless framework for Kubernetes keeping warm pools of language containers to achieve sub-100ms cold starts without vendor lock-in.

- **[LLRT (`awslabs/llrt`)](https://github.com/awslabs/llrt)** [![GitHub_Stars](https://img.shields.io/github/stars/awslabs/llrt?style=social&color=white)](https://github.com/awslabs/llrt/stargazers)  
  Experimental, ultra-lightweight JavaScript runtime built in Rust and QuickJS offering up to 10x faster cold starts than Node.js for serverless functions.

- **[Apache OpenWhisk (`apache/openwhisk`)](https://github.com/apache/openwhisk)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/openwhisk?style=social&color=white)](https://github.com/apache/openwhisk/stargazers)  
  Distributed, event-driven open-source serverless cloud platform executing functions in response to events at any scale across polyglot container runtimes.

- **[Cloud Hypervisor (`cloud-hypervisor/cloud-hypervisor`)](https://github.com/cloud-hypervisor/cloud-hypervisor)** [![GitHub_Stars](https://img.shields.io/github/stars/cloud-hypervisor/cloud-hypervisor?style=social&color=white)](https://github.com/cloud-hypervisor/cloud-hypervisor/stargazers)  
  Open-source Virtual Machine Monitor (VMM) written in Rust on top of KVM/MSHV for running modern, lightweight cloud-native and serverless workloads.

- **[Spin (`fermyon/spin`)](https://github.com/fermyon/spin)** [![GitHub_Stars](https://img.shields.io/github/stars/fermyon/spin?style=social&color=white)](https://github.com/fermyon/spin/stargazers)  
  Open-source developer tool and runtime for building and executing ultra-fast, sub-millisecond cold-start WebAssembly serverless microservices and web apps across edge and cloud nodes.

- **[Knative Serving (`knative/serving`)](https://github.com/knative/serving)** [![GitHub_Stars](https://img.shields.io/github/stars/knative/serving?style=social&color=white)](https://github.com/knative/serving/stargazers)  
  CNCF open-source Kubernetes-based platform providing scale-to-zero request routing, traffic splitting, immutable revisions, and CloudEvents-driven serverless execution.

- **[Fn Project (`fnproject/fn`)](https://github.com/fnproject/fn)** [![GitHub_Stars](https://img.shields.io/github/stars/fnproject/fn?style=social&color=white)](https://github.com/fnproject/fn/stargazers)  
  Container-native, cloud-agnostic open-source serverless platform supporting any programming language and runnable locally on laptops or across distributed clusters.

- **[Nuclio (`nuclio/nuclio`)](https://github.com/nuclio/nuclio)** [![GitHub_Stars](https://img.shields.io/github/stars/nuclio/nuclio?style=social&color=white)](https://github.com/nuclio/nuclio/stargazers)  
  High-performance open-source serverless framework focused on real-time data, I/O, and GPU-accelerated AI/ML workloads with minimal latency overhead.

- **[Miniflare (`cloudflare/miniflare`)](https://github.com/cloudflare/miniflare)** [![GitHub_Stars](https://img.shields.io/github/stars/cloudflare/miniflare?style=social&color=white)](https://github.com/cloudflare/miniflare/stargazers)  
  High-fidelity open-source local simulator for Cloudflare Workers, D1, R2, KV, Queues, and Durable Objects enabling instant offline edge development and testing.

- **[wasmCloud (`wasmCloud/wasmCloud`)](https://github.com/wasmCloud/wasmCloud)** [![GitHub_Stars](https://img.shields.io/github/stars/wasmCloud/wasmCloud?style=social&color=white)](https://github.com/wasmCloud/wasmCloud/stargazers)  
  CNCF open-source distributed application runtime built on WebAssembly and NATS enabling portable, capability-driven serverless actors to run seamlessly across edge and multi-cloud clusters.

- **[Wasmi (`wasmi-labs/wasmi`)](https://github.com/wasmi-labs/wasmi)** [![GitHub_Stars](https://img.shields.io/github/stars/wasmi-labs/wasmi?style=social&color=white)](https://github.com/wasmi-labs/wasmi/stargazers)  
  Efficient, lightweight WebAssembly interpreter written in Rust designed for constrained edge devices, embedded systems, and deterministic serverless execution.

- **[Golem Cloud (`golemcloud/golem`)](https://github.com/golemcloud/golem)** [![GitHub_Stars](https://img.shields.io/github/stars/golemcloud/golem?style=social&color=white)](https://github.com/golemcloud/golem/stargazers)  
  Open-source durable serverless computing platform built on WebAssembly that persists worker execution state across failures.

- **[Wizer (`bytecodealliance/wizer`)](https://github.com/bytecodealliance/wizer)** [![GitHub_Stars](https://img.shields.io/github/stars/bytecodealliance/wizer?style=social&color=white)](https://github.com/bytecodealliance/wizer/stargazers)  
  Open-source WebAssembly pre-initializer that snapshots initialized heap state at build time to eliminate runtime cold starts.

- **[Supabase Edge Runtime (`supabase/edge-runtime`)](https://github.com/supabase/edge-runtime)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/edge-runtime?style=social&color=white)](https://github.com/supabase/edge-runtime/stargazers)  
  Open-source web server built on Deno that hosts and executes multiple isolated JavaScript/TypeScript edge functions concurrently inside a single container.

---

## 🤝 How to Contribute

Contributions are welcome! Feel free to open a Pull Request to add new Edge Serverless Compute platforms, update pricing/free-tier details, or add emerging open-source projects. Please keep descriptions factual and link to official sites or GitHub repositories.

---

## ⚠️ Disclaimer

Pricing, free-tier limits, valuations, and GitHub Stars_Counts are accurate as of December 2026 and are subject to change over time. Always verify current terms on the respective provider's official pricing page.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Edge-Serverless-Compute&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Edge-Serverless-Compute&type=date&legend=top-left)

---

## 💖 Support

Thank you for checking out **Awesome Edge Serverless Compute**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute updates
- 📢 **Share** it with your team and developer community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)** to support ongoing maintenance and curation!
