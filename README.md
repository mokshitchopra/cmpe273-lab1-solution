# CMPE 273 – Week 1 Lab 1: Distributed System Implementation

This repository contains my submission for Lab 1, where I built a locally distributed system with two services communicating over HTTP.

## Implementation Details
I chose the **python-http** track using Flask and the `requests` library.

### My Approach
I built two independent services:
- **Service A** (Echo API): Listens on port 8080 and echoes back messages.
- **Service B** (Client Agent): Listens on port 8081, acts as a proxy that calls Service A, and aggregates the response.

## Submission Details
- **Student Name**: Mokshit Chopra
- **GitHub Repository**: [https://github.com/mokshitchopra/cmpe273-lab1-solution](https://github.com/mokshitchopra/cmpe273-lab1-solution)

## How to Run Locally

### Prerequisites
- Python 3.10+
- Pip

### Steps
1.  **Install Dependencies**:
    ```bash
    pip install -r python-http/service-a/requirements.txt
    pip install -r python-http/service-b/requirements.txt
    ```

2.  **Start Service A** (Terminal 1):
    ```bash
    python3 python-http/service-a/app.py
    ```
    Runs on http://127.0.0.1:8080

3.  **Start Service B** (Terminal 2):
    ```bash
    python3 python-http/service-b/app.py
    ```
    Runs on http://127.0.0.1:8081

## Proof of Execution

### Success Case
I verified that Service B successfully calls Service A and returns a combined response.

**Command:**
```bash
curl "http://127.0.0.1:8081/call-echo?msg=hello"
```

**Output:**
```json
{"service_a":{"echo":"hello"},"service_b":"ok"}
```

**Service B Logs:**
```
2026-02-02 00:04:17,059 service=B endpoint=/call-echo status=ok latency_ms=4
```

### Failure Case
I demonstrated independent failure by stopping Service A. As expected, Service B handled the connection refusal gracefully by returning a 503 error instead of crashing.

**Command:**
```bash
curl -i "http://127.0.0.1:8081/call-echo?msg=hello"
```

**Output:**
```
HTTP/1.1 503 SERVICE UNAVAILABLE
...
{"error":"HTTPConnectionPool(host='127.0.0.1', port=8080): Max retries exceeded with url: /echo?msg=hello (Caused by NewConnectionError(\"HTTPConnection(host='127.0.0.1', port=8080): Failed to establish a new connection: [Errno 61] Connection refused\"))","service_a":"unavailable","service_b":"ok"}
```

**Service B Logs:**
```
2026-02-02 00:04:31,023 service=B endpoint=/call-echo status=error error="HTTPConnectionPool(host='127.0.0.1', port=8080): Max retries exceeded with url: /echo?msg=hello (Caused by NewConnectionError(\"HTTPConnection(host='127.0.0.1', port=8080): Failed to establish a new connection: [Errno 61] Connection refused\"))" latency_ms=0
```

## What makes this distributed?
I consider this system distributed because it consists of two independent processes (Service A and Service B) that run separately and do not share memory. They communicate exclusively over a network protocol (HTTP) to exchange information. Furthermore, my implementation demonstrates partial failure: even when Service A stops working, Service B continues to run and handles the failure gracefully by returning an error response instead of crashing, which is a key characteristic of robust distributed systems.
