---
date: '2026-12-29T17:54:11-03:00'
draft: false
title: "Containers Aren't Automatically Secure. Here's What I Changed in My Docker Setup."
tags:
- docker
- security
- devops
- homelab
- kubernetes
---
![Docker Scout quickview output on default nginx:latest](/images/Scout-Status.png)

*Running `docker scout quickview` on default `nginx:latest` shows policy status FAILED, 4 critical and 20 high vulnerabilities, and running as root by default.*

While studying for the CKAD and planning more of my homelab I wanted to review Docker fundamentals. Most people follow tutorials online which is great, however they typically only do walkthroughs on using `docker run`, publishing some ports, and basic how-tos. That’s great for learning but not for anything beyond the basics.

While reviewing my setup and my studies the thought came to create a write-up on how to form habits to implement practical and secure setups for Docker. Using default setups from walkthroughs can lead to oversized images, root privileged processes, and secrets accidentally built into layers.

Below are some key terms and practical habits I’ve established when setting up my containers.

## Linux Fundamentals Actually Matter:

It’s good to note that virtual machines have their own kernel while containers use the host’s Linux kernel and rely on its baked-in Linux features for isolation. Below are some helpful features to keep in mind as we try to build a habit of secure container setups.

- **Namespaces** - Give a container its own view of processes, networking, mount points, users, and hostnames.
- **Cgroups** - Place caps on CPU, memory, and I/O containers are allowed to use.
- **Layered filesystems (OverlayFS)** - Let containers share common read-only image layers instead of duplicating everything on disk.

Understanding that containers share the host kernel and that isolation isn't automatic is important as how the image is built and locked down matters a lot if something goes wrong and you need to troubleshoot.

![Docker stats output showing 64 MiB cgroups memory limits](/images/Cgroups-limitations.png)

*This shows Cgroups in action. It’s limiting the two `dad-joke-dashboard` containers at 64 MiB of memory while the last container can utilize the full 8 GiB.*

## What I Changed in My Docker Setup:

### Use Non-root by default

- Many official images run as root by default which is a problem. See [this article](https://www.howtogeek.com/devops/why-processes-in-docker-containers-shouldnt-run-as-root/). [^1]
- Use unprivileged images when available.
- When building a personal image, create a dedicated user to then use before starting the app. Also use a non-privileged port like `8080` instead of `80`.

### Use smaller images with multistage builds

- Initially, it’s tempting to install build tools, compile or prep files, and ship the whole thing in one image. Instead, I use multi-stage builds for a smaller, faster, and more secure setup.
- One stage installs build dependencies and produces what is needed, then only the final artifact gets copied into a minimal runtime image like an Alpine or slim base.
- I also use a `.dockerignore` file to keep local junk, `.git` folders, and `.env` files out of the build altogether.

### Use pinned versions and no baked-in secrets

- Using `:latest` seems great until an update breaks something at the worst time and you don’t know what version you were actually running. Pinning specific tags makes the build repeatable.
- Never copy passwords, API keys, or tokens into an image. Secrets belong at runtime through environment variables or a secret manager, not inside the Dockerfile.

### Health checks and image scanning

- Containers can show up as “running” in `docker ps` even when the app inside is stuck.
- Adding a `HEALTHCHECK` lets Docker test whether the service is actually responding, and running a scanner like Trivy or Docker Scout against the built image catches known CVEs before anything goes live.

Short example of a hardened, multistage Dockerfile below:

```dockerfile
FROM python:3.13-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.13-slim
WORKDIR /app

RUN useradd --create-home --uid 10001 appuser
COPY --from=builder /install /usr/local
COPY app.py .

USER appuser
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD python -c \
  "import urllib.request as u; u.urlopen('http://127.0.0.1:8080/health')" \
  || exit 1

CMD ["python", "app.py"]
```

![Docker Compose ps and id output verifying healthy non-root containers](/images/hardened-non-root.png)

*Verifying my hardened [Dad Joke Dashboard](https://github.com/its-michaelroy/lab/tree/main/containers/dad-joke-dashboard) setup, where both services report `healthy`, `web` on port `8080`, and both containers running as non-root (`uid=101`).*

So far this has been a great experience on how to properly set up containers. Transferring previous knowledge from Git has also helped things click a lot faster for my CKAD prep.

Next post could cover more of my homelab setup, Linux node checklists, or another piece of my CKAD prep, along with honest updates on what broke and how I fixed it.

If you run Docker in production or in a homelab, what’s one security or workflow habit you wish you had started using earlier? Let me know below!

*Originally published on [Substack](https://michaelaroy.substack.com/p/containers-arent-automatically-secure).*

[^1]: [Why Processes in Docker Containers Shouldn't Run as Root](https://www.howtogeek.com/devops/why-processes-in-docker-containers-shouldnt-run-as-root/)
