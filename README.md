# 🐧 linux-setup

### From a fresh Ubuntu installation to a powerful development workstation.

A modular, customizable Ubuntu post-installation toolkit designed for developers, gamers, technology enthusiasts, and Linux power users.

The goal is not simply to install software, but to build a modern, high-performance Linux environment while making it easier to discover new tools and technologies.

## ✨ Features

- **Modular architecture** — Easily expand, customize, enable, or disable individual installation modules.
- **Heavily commented code** — Understand what the scripts do, how they work, and how to modify them.
- **Next-generation tools** — Take advantage of modern, high-performance software built with languages such as Rust and Zig.
- **Centralized configuration** — All those difficult-to-remember packages, codecs, dependencies, commands, and system tweaks in one place.
- **Dotfiles** — Reusable configuration files for a consistent working environment.
- **Developer focused** — Build a workstation capable of everything from web development and AI to game development and electronics.
- **Customizable desktop** — Improve GNOME usability without imposing a completely different desktop layout.

---

## 📦 Modules

### 🔄 Update Module

- Refresh package repositories.
- Upgrade existing software.
- Bring the operating system up to date.

### 📦 Base Module

Essential packages and additional software distribution systems.

- **Flatpak** — Universal Linux application distribution.
- **AppImage** — Support for portable Linux applications.
- **Nala** — An alternative APT frontend featuring parallel downloads, mirror selection, improved formatting, and transaction history.

### 💻 Terminal Module

A modern, powerful, and responsive terminal environment.

Designed to run independently or as part of the main installation script.

- **Zsh** — A powerful and highly customizable interactive shell.
- **Oh My Zsh** — A community-driven Zsh configuration framework with an extensive collection of plugins.
- **Powerlevel10k** — A fast, customizable terminal prompt with Git integration.
- **Ghostty** — A GPU-accelerated, feature-rich terminal emulator written primarily in Zig.
- **Dotfiles** — Preconfigured shell and terminal settings.

### 🖥️ Desktop Module

A collection of useful desktop applications, utilities, and productivity tools for everyday use.

### 🎬 Multimedia Module

All those easily forgotten multimedia packages in one place.

- Audio and video codecs.
- DVD and Blu-ray playback dependencies.
- Multimedia libraries.
- Media playback support.

### 🎮 Gaming Module

Transform your Ubuntu installation into a Linux gaming workstation.

- **Steam** — PC gaming platform with Proton compatibility support.

### 🛠️ Development Module

General-purpose development tools, command-line utilities, and editors.

- **Visual Studio Code** — Extensible source code editor.
- Essential development packages.
- Command-line productivity tools.

### ⚡ Node.js Module

modern JavaScript and TypeScript support.

- **Node.js** — JavaScript runtime.
- **npm** — JavaScript package manager.
- **Bun** — A high-performance JavaScript runtime, package manager, bundler, and test runner written primarily in Zig.

### 🐍 Python Module

An environment for Python development, automation, AI, machine learning, and data science.

- **Conda** — Package and environment management for scientific computing and data science.
- **uv** — An extremely fast Python package and project manager written in Rust.
- **PyCharm** — JetBrains' Python development environment.

### ☕ Java Module

- Java runtime environment.
- Java application support.

### 🧊 Docker Module

Containerized application development and deployment.

- Docker Engine.
- Docker container management.

### ☸️ Kubernetes Module

A local environment for experimenting with container orchestration.

- **Minikube** — Run a local Kubernetes cluster.
- **kubectl** — Kubernetes command-line management tool.

### 🗄️ Database Module

Database servers and management tools for application development.

- **PostgreSQL** — Advanced open-source relational database.
- **Redis** — High-performance in-memory data store.
- **Valentina Studio** — Graphical database management and development tool.

### 🕹️ Unity Module

- **Unity Hub** — Manage Unity installations and game development projects.

### 🤖 Electronics Module

Tools for electronics, microcontrollers, embedded systems, and hardware experimentation.

- **Arduino IDE** — Develop and upload software to Arduino-compatible microcontrollers.

### 🧱 Firewall Module

- Firewall installation and configuration.
- Basic workstation network protection.

### 🚀 System Tuning Module

System-level configuration and performance optimizations intended to improve responsiveness and efficiency.

### 🎨 GNOME Setup Module

All those little usability improvements that make a fresh Ubuntu installation more comfortable to use.

- 12-hour clock format.
- Minimize applications on dock icon click.
- GNOME Tweaks.
- GNOME extension management.
- Desktop usability improvements.
- preserves the existing desktop layout rather than imposing a custom one.

### 🧹 Cleanup Module

- Remove unnecessary dependencies.
- Clean downloaded package caches.
- Remove obsolete packages where appropriate.

---

## 🧬 Project Philosophy

**Install smarter. Work faster. Keep evolving.**

Linux Setup is intended to be an evolving collection of useful technologies, configuration techniques, performance improvements, and development tools.

Rather than repeatedly rebuilding a workstation from memory, capture that knowledge in reusable, documented, modular scripts.

Every fresh installation becomes an opportunity to build a better development environment.
