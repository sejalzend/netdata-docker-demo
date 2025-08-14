# Monitor System Resources Using Netdata

## 🌻  Objective

Install Netdata via Docker and visualize system performance metrics (CPU, memory, disk, Docker containers).

## 🌱 Steps Completed

### 1. Install Netdata with Docker

```bash
$ docker run -d --name=netdata -p 19999:19999 netdata/netdata
```

### 2. Access the Dashboard

Open in browser: **http://localhost:19999**

### 3. Monitor Key Metrics

- CPU: Real-time usage per core

- Memory: RAM allocation and usage

- Disk: I/O operations and space

- Docker: Container resource usage (if running)

### 4. Explore Logs 

```bash
$ docker exec -it netdata cat /var/log/netdata/error.log
```

### 5. Screenshots

Saved screenshots of:

- System overview

- Docker container metrics

- CPU/Memory charts

## 🌟 Key Learnings

- Netdata provides real-time monitoring with zero configuration.

- Lightweight alternative to tools like Prometheus for quick debugging.

- Auto-detects running services (Docker, apps, system metrics)

You’ve just leveled up your monitoring skills with Netdata! 🚀📊 Now you can spy on your system like a pro 🕵️🔍

