# Awesome-Edge-Serverless-Compute

## Top Edge Serverless Compute Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on V8 & WebAssembly Isolate Runtimes, Serverless FaaS Platforms, MicroVM Scale-to-Zero Compute, Edge Frameworks & Local Worker Simulators*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Edge Serverless Compute**. These runtimes and platforms execute event-driven functions, HTTP middleware, and stateful microservices across globally distributed edge PoPs and cloud regions—eliminating cold starts via lightweight V8 isolates, WebAssembly (Wasm) sandboxes, and Firecracker microVMs while scaling automatically from zero to millions of concurrent requests.



**Examples** include Cloudflare Workers, AWS Lambda (including Lambda@Edge), Deno Deploy, Fastly Compute, Vercel Edge Functions, Netlify Edge Functions, Fly.io, Modal, Val Town, and Google Cloud Run (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, V8 isolate & JavaScript/TypeScript serverless engines (workerd, Deno, Supabase Edge Runtime, Bun), WebAssembly serverless runtimes (Spin, wasmCloud, WasmEdge, Wasmtime), Kubernetes FaaS platforms (OpenFaaS, Knative, Fission), and microVM engines (Firecracker, Kata Containers) — ideal for serverless architects, edge developers, platform engineers, and distributed systems builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[workerd (Cloudflare Workers Runtime)](https://github.com)**  

  Flagship open-source JavaScript and WebAssembly serverless runtime powering Cloudflare Workers, enabling developers to self-host multi-tenant V8 isolate compute anywhere.



- **[Deno (`denoland/deno`)](https://github.com)**  

  Modern, secure open-source JavaScript and TypeScript runtime featuring Web Standard APIs, fine-grained permission sandboxing, and self-hostable serverless execution.



- **[Supabase Edge Runtime (`supabase/edge-runtime`)](https://github.com)**  

  Open-source web server built on Deno that hosts and executes multiple isolated JavaScript/TypeScript edge functions concurrently inside a single container.



- **[Spin (Fermyon / CNCF)](https://github.com)**  

  Open-source developer tool and runtime for building and executing ultra-fast, sub-millisecond cold-start WebAssembly serverless microservices and web apps across edge and cloud nodes.



- **[wasmCloud](https://github.com)**  

  CNCF open-source distributed application runtime built on WebAssembly and NATS enabling portable, capability-driven serverless actors to run seamlessly across edge and multi-cloud clusters.



- **[WasmEdge](https://github.com)**  

  CNCF lightweight, high-performance WebAssembly runtime optimized for cloud-native serverless functions, edge microservices, and sandboxed AI inference.



- **[Wasmtime (Bytecode Alliance)](https://github.com)**  

  Fast, secure, standards-compliant open-source runtime for WebAssembly and WASI, serving as the foundational execution sandbox for modern Wasm edge platforms (including Fastly Compute).



- **[OpenFaaS](https://github.com)**  

  Popular open-source serverless functions framework making it simple to package and deploy event-driven functions and microservices onto Kubernetes and edge clusters with auto-scaling.



- **[Knative Serving & Eventing](https://github.com)**  

  CNCF open-source Kubernetes-based platform providing scale-to-zero request routing, traffic splitting, immutable revisions, and CloudEvents-driven serverless execution.



- **[Fission](https://github.com)**  

  Fast, open-source serverless framework for Kubernetes keeping warm pools of language containers to achieve sub-100ms cold starts without vendor lock-in.



- **[Apache OpenWhisk](https://github.com)**  

  Distributed, event-driven open-source serverless cloud platform executing functions in response to events at any scale across polyglot container runtimes.



- **[Fn Project](https://github.com)**  

  Container-native, cloud-agnostic open-source serverless platform supporting any programming language and runnable locally on laptops or across distributed clusters.



- **[Nuclio](https://github.com)**  

  High-performance open-source serverless framework focused on real-time data, I/O, and GPU-accelerated AI/ML workloads with minimal latency overhead.



- **[Firecracker (AWS)](https://github.com)**  

  Open-source Virtual Machine Monitor (VMM) written in Rust purpose-built for creating secure, multi-tenant serverless microVMs in milliseconds—powering AWS Lambda and Fly.io.



- **[Kata Containers](https://github.com)**  

  Open-source container runtime utilizing lightweight hardware-virtualized microVMs to give untrusted serverless workloads strong kernel-level isolation.



- **[Hono](https://github.com)**  

  Ultrafast, lightweight, Web Standards-based open-source web framework built specifically for edge serverless runtimes (Cloudflare Workers, Deno, Bun, Fastly Compute, AWS Lambda).



- **[Nitro (UnJS)](https://github.com)**  

  Universal open-source server toolkit compiling TypeScript APIs and full-stack SSR apps into zero-config bundles for any edge worker, serverless function, or Node/Bun runtime.



- **[Bun (`oven-sh/bun`)](https://github.com)**  

  All-in-one high-speed JavaScript/TypeScript runtime engineered with JavaScriptCore for rapid cold starts, native HTTP serving, and low memory usage in serverless containers.



- **[Miniflare (Cloudflare Workers Local Simulator)](https://github.com)**  

  High-fidelity open-source local simulator for Cloudflare Workers, D1, R2, KV, Queues, and Durable Objects enabling instant offline edge development and testing.



- **[LocalStack](https://github.com)**  

  Comprehensive open-source cloud service emulator allowing developers to run and test AWS Lambda, API Gateway, SQS, and DynamoDB serverless architectures completely offline.



### Additional Strong Open-Source Options



- **[LLRT (Low Latency Runtime - AWS Labs)](https://github.com)** — Experimental, ultra-lightweight JavaScript runtime built in Rust and QuickJS offering up to 10x faster cold starts than Node.js for serverless functions.

- **[Golem Cloud (`golemcloud/golem`)](https://github.com)** — Open-source durable serverless computing platform built on WebAssembly that persists worker execution state across failures.

- **[Wizer (Bytecode Alliance)](https://github.com)** — Open-source WebAssembly pre-initializer that snapshots initialized heap state at build time to eliminate runtime cold starts.

- **[KEDA (Kubernetes Event-driven Autoscaling)](https://github.com)** — CNCF graduated autoscaler enabling scale-to-zero (`0 -> N`) for containerized serverless workers driven by HTTP traffic, Kafka, Redis, or SQS queues.
