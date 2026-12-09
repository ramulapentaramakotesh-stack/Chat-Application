# 💬 Chat-Application: Multithreaded Java TCP Socket Messaging

<div align="center">
  <img src="assets/banner.png" alt="Java Socket Chat Application Banner" width="100%" />
</div>

<br />

<div align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TCP_Sockets-java.net-007396?style=for-the-badge" alt="TCP Sockets" />
  <img src="https://img.shields.io/badge/Multithreading-java.lang.Thread-38bdf8?style=for-the-badge" alt="Multithreading" />
  <img src="https://img.shields.io/badge/Port-55555-34d399?style=for-the-badge" alt="Port 55555" />
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="MIT License" />
</div>

<br />

> **Core Java Socket Programming:** A lightweight, multithreaded TCP Client–Server console chat application built purely with the Java Standard Library (`java.net.*`, `java.io.*`, `java.util.Scanner`) supporting concurrent client connections on port `55555`.

---

## 📖 Table of Contents

1. [Overview & Core Features](#-overview--core-features)
2. [Architecture & Communication Flow](#-architecture--communication-flow)
3. [Repository Files](#-repository-files)
4. [Prerequisites](#-prerequisites)
5. [Compilation & Execution](#-compilation--execution)
6. [Interactive Chat Protocol](#-interactive-chat-protocol)
7. [Contributors & License](#-contributors--license)

---

## 🚀 Overview & Core Features

* **Multithreaded Connection Dispatcher (`Serverside.java`):** Listens on TCP port `55555` via `ServerSocket` and spawns a dedicated `Server` worker thread (`extends Thread`) for each incoming client socket while tracking connected clients (`Serverside.count`).
* **Full-Duplex Stream Messaging (`Clientside.java` & `Server`):** Uses `BufferedReader` (`InputStreamReader`) and auto-flushing `PrintWriter` (`autoFlush = true`) over `Socket` streams for clean line-by-line bidirectional communication.
* **Session Control Commands:** Supports explicit `START` handshake at the client prompt and graceful connection teardown when either side sends `STOP`.
* **Zero External Dependencies:** Runs anywhere a standard Java Development Kit (JDK) is installed.

---

## 🏗️ Architecture & Communication Flow

<div align="center">
  <img src="assets/architecture.png" alt="Chat Application Architecture" width="100%" />
</div>

<br />

1. `Serverside` binds a `ServerSocket` to port `55555` and waits in an accept loop.
2. Each `Clientside` instance opens `new Socket("localhost", 55555)`.
3. Upon accepting a client connection, `Serverside` instantiates and starts a new `Server` thread that increments `Serverside.count`, assigns the client index (`CLIENT1`, `CLIENT2`, …), and runs its read/reply loop independently.
4. Typing `STOP` on either the client or server cleanly closes `PrintWriter`, `BufferedReader`, and the TCP `Socket`.

---

## 📂 Repository Files

```text
Chat-Application/
├── assets/
│   ├── banner.png         # Repository hero banner
│   └── architecture.png   # Client–Server thread architecture diagram
├── Serverside.java        # Main multithreaded server entrypoint + Server(Thread) handler
├── Clientside.java        # Interactive TCP client console application
├── Server.java            # Earlier draft of the Server thread class
└── README.md
```

---

## 🔑 Prerequisites

* **Java Development Kit (JDK 8 or higher)** installed with `javac` and `java` available in your `PATH`.
* TCP port **`55555`** available on `localhost` (not blocked by a firewall).

---

## 🏃 Compilation & Execution

1. **Clone the repository:**

   ```bash
   git clone https://github.com/ramulapentaramakotesh-stack/Chat-Application.git
   cd Chat-Application
   ```

2. **Compile the Java source files:**

   ```bash
   javac Serverside.java Clientside.java
   ```

3. **Start the Server (Terminal 1):**

   ```bash
   java Serverside
   ```

4. **Connect one or more Clients (Terminal 2+):**

   ```bash
   java Clientside
   ```

---

## 💬 Interactive Chat Protocol

1. On the client terminal, enter `START` when prompted (`DO YUH WANT TO CHAT WITH THE SERVER , IF YES : TYPE 'START' ...`).
2. Type a message at the `ME :-` prompt; the server displays it as `CLIENT1:- <message>` and waits for your reply at `TO CLIENT1 :-`.
3. Type `STOP` from either side at any time to terminate the session and release the socket.

---

### 👨‍💻 Contributors

**Ramakotesh Ramulapenta** • [`@ramulapentaramakotesh-stack`](https://github.com/ramulapentaramakotesh-stack)

### 📄 License

This project is licensed under the **MIT License**.
