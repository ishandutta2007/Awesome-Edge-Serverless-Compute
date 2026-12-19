# Awesome-Edge-Serverless-Compute

# Top Edge Serverless Compute Ecosystem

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

- **[Cloudflare Workers](https://cloudflare.com)**  
  Global serverless edge compute platform running JavaScript, TypeScript, Python, and WebAssembly inside V8 isolates across 300+ cities with zero cold starts, Durable Objects, and D1/KV/R2 bindings.

- **[AWS Lambda & Lambda@Edge](https://amazon.com)**  
  Industry-standard event-driven serverless compute service executing code across AWS regions and CloudFront edge locations with automatic concurrency scaling and pay-per-millisecond billing.

- **[Deno Deploy](https://deno.com)**  
  Globally distributed serverless JavaScript and TypeScript isolate runtime built on Deno offering sub-millisecond cold starts, built-in Deno KV, queues, and native Web Standard APIs.

- **[Fastly Compute](https://fastly.com)**  
  WebAssembly-powered serverless edge computing environment executing compiled Rust, Go, JavaScript, and C++ applications across Fastly's high-speed global edge network.

- **[Vercel Edge Functions & Fluid Compute](https://vercel.com)**  
  Serverless and edge compute layer enabling dynamic request routing, streaming SSR, geolocation personalization, and low-latency API execution close to end users.

- **[Netlify Edge Functions](https://netlify.com)**  
  Deno-powered serverless runtime integrated into Netlify's global edge network for modifying HTTP requests/responses, A/B testing, and localized content delivery.

- **[Fly.io (Fly Machines)](https://fly.io)**  
  Distributed application platform launching fast-booting Firecracker microVMs on demand across 30+ global regions with automatic scale-to-zero and Anycast routing.

- **[Modal](https://modal.com)**  
  Serverless Python cloud runtime allowing developers to run high-concurrency CPU/GPU functions, scheduled jobs, and AI inference endpoints in milliseconds via simple code decorators.

- **[Val Town](https://val.town)**  
  Social, browser-native serverless JavaScript/TypeScript platform for writing, hosting, scheduling, and chaining lightweight HTTP endpoints, cron jobs, and email handlers instantly.

- **[Google Cloud Run](https://google.com)**  
  Fully managed serverless container platform running stateless HTTP and event-driven services with rapid scale-to-zero, GPU support, and multi-region deployment.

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
