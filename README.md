<h1 align="center">💬 WishCord — Java Chat Application</h1>

<p align="center"><strong>My first chat application — exploring what happens behind the Send button.</strong></p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-E76F00?style=for-the-badge&logo=openjdk&logoColor=white">
  <img alt="Swing" src="https://img.shields.io/badge/GUI-Java_Swing-2563EB?style=for-the-badge">
  <img alt="TCP" src="https://img.shields.io/badge/Networking-TCP_Sockets-0891B2?style=for-the-badge">
  <img alt="Threads" src="https://img.shields.io/badge/Concurrency-Multithreading-7C3AED?style=for-the-badge">
  <img alt="Status" src="https://img.shields.io/badge/Status-Learning_Project-238636?style=for-the-badge">
</p>

---

## 👋 The story behind it

WishCord is my first chat application, built in Java as an exploration of network programming, desktop interfaces and object-oriented software design.

Sending a message in a modern chat application feels effortless, but there is so much happening underneath: network connections, message serialization, background threads, user state and graphical interfaces.

That is exactly what makes projects like this interesting to me. I enjoy taking familiar applications apart conceptually and learning how to build their individual pieces myself.

This repository represents a step in my learning journey, not an attempt to compete with modern messaging platforms.

## ✨ What's inside?

The client-side implementation includes:

- 💬 Text messages addressed to one or multiple recipients.
- 🖼️ Image attachments and user profile pictures.
- 👥 Connected-user and friend lists.
- 🕒 Timestamps displayed alongside received messages.
- 🔌 TCP socket communication with a server.
- 🧵 A background reader thread for incoming messages.
- 💾 Local persistence of user profiles and friend lists through Java serialization.

These features are implemented in the client code but have not been independently tested end to end.

## 🧠 How it works

The code follows a **Boundary–Control–Entity** organization, separating interface and communication components, application logic and data models.

```mermaid
flowchart LR
    UI["Swing interface"] <--> C["Client controller"]
    C --> TX["ObjectOutputStream"]
    RX["ObjectInputStream"] --> R["Background reader thread"]
    R --> C
    TX --> S["TCP server"]
    S --> RX
    C <--> D["Local user storage"]
```

The client opens a TCP socket, sends serialized Java objects and listens for messages or user-list updates in a dedicated reader thread.

HashMaps are used to organize users, friends, message recipients and UI components associated with connected users.

## 📂 Project structure

The Java source is located in [DA339A_UP_25/Client/src/](DA339A_UP_25/Client/src/).

| Package | Responsibility |
| --- | --- |
| [Boundary](DA339A_UP_25/Client/src/Boundary/) | Swing windows and panels, socket streams and local persistence |
| [Control](DA339A_UP_25/Client/src/Control/) | Client lifecycle, message handling, user state and background reading |
| [Entity](DA339A_UP_25/Client/src/Entity/) | Serializable user and message models |

## 🛠️ Technologies and concepts

- Java, Swing and AWT
- TCP sockets and client–server communication
- ObjectInputStream and ObjectOutputStream
- Multithreading and asynchronous message reception
- HashMaps and object-oriented programming
- File I/O and object serialization

## ⚙️ Exploring the project

**Requirements:** JDK 17 or newer and a desktop environment for Swing.

```bash
git clone https://github.com/FadoomaN/Chat-Application.git
cd Chat-Application/DA339A_UP_25/Client
```

Open the Client directory in IntelliJ IDEA and mark `src/` as a source root. The entry point is `Control.Client`.

You can also compile the source from the Client directory:

```bash
javac -d build src/Boundary/*.java src/Control/*.java src/Entity/*.java
```

**Important:** This repository currently contains the client source, not a complete runnable server implementation. To establish a working chat session, a compatible server must be available and the hard-coded host and port in `Control/Client.java` must match that server. Some resource paths and local data may also need adjustment. The current build and runtime behavior have not been independently verified.

## 🔧 What I would improve today

Looking back at an earlier project is a great way to see how much there is still to learn.

- [ ] Add a documented, runnable server implementation.
- [ ] Make connection settings configurable.
- [ ] Improve disconnection handling and input validation.
- [ ] Schedule Swing updates on the Event Dispatch Thread.
- [ ] Replace Java object deserialization over the network with a safer, validated message protocol.
- [ ] Add authentication, encrypted transport and automated tests.

This is a learning project and should not be exposed to untrusted networks in its current form.

## 💡 What this project represents

For me, projects like this are about understanding the fundamentals. Building a chat client is a chance to explore how software communicates, manages state and responds to events while staying interactive.

It doesn't have to be perfect to be worth sharing. Every project is an opportunity to experiment, learn and become a better engineer.

---

<p align="center">
  <a href="https://github.com/FadoomaN">Fadi Al Hazim</a> · <a href="https://fadialhazim.com">Follow my engineering journey</a><br>
  <em>Stay curious. Keep building. Never stop learning. 🚀</em>
</p>
