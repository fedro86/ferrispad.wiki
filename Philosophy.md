# Philosophy

FerrisPad is built with a strict technical "constitution." These principles are immutable and guide every feature decision.

## 1. 0% CPU Idle and RAM Frugality

If the user is not interacting with the editor, CPU usage must be zero. No background indexers, no file watchers, no daemons. Memory is actively managed and returned to the OS when no longer needed.

## 2. True Event-Driven Design

Features must be reactive, not proactive.

- **Yes:** Syntax highlighting, line numbers, tab groups — things that respond to user actions
- **No:** Language servers, background code analysis, constant disk searching — things that run on their own

## 3. Instant Utility

Speed is the primary feature. FerrisPad opens instantly. No splash screens, no loading bars, no initialization lag.

## 4. Single Self-Contained Binary

One executable, no runtime dependencies. The Lua scripting engine is statically linked. No Node.js, Python, or JVM required.

## 5. Sandboxed Plugins

Plugins are welcome but must respect the event-driven core. No background crawling, no persistent polling, no unrestricted system access. User consent is required for sensitive operations.

## 6. Privacy and Security

Zero telemetry. No anonymous pings, no usage stats. Auto-update checks run once at startup and stop. All external input is treated as untrusted. Rust's ownership model prevents entire classes of memory vulnerabilities.

## 7. Digital Ergonomics

The editor must feel right. Stability, predictability, and a clean interface that helps you organize your work without trying to "understand" your code.

---

Read the full [PHILOSOPHY.md](https://github.com/fedro86/ferrispad/blob/master/PHILOSOPHY.md) in the repository.
