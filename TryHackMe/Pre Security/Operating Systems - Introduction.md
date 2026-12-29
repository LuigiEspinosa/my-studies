---
source: tryhackme
slug: tryhackme/pre-security/operating-systems-introduction
status: done
started: 2026-12-29
finished: 2026-12-29
tags: [operating-systems, kernel, cli]
code: []
kind: note
---

# Operating Systems - Introduction

[Operating Systems - Introduction (TryHackMe)](https://tryhackme.com/room/operatingsystemsintroduction)

An **operating system** (OS) is the core software that coordinates everything happening on a computer. It sits between the user, applications, and the system’s physical hardware, acting as the invisible manager that keeps the entire machine running as one unified system.

A helpful analogy is to think of your computer as a busy airport, with all its components functioning together.

- Your **hardware** (CPU, RAM, storage, connected devices): The runways, airplanes, fuel systems, radar, and other physical infrastructure.
- Your **applications** (web browser, game launcher): The various airlines and their passengers, all trying to take off, land, and request services.
- Your **operating system** (Windows, Linux, macOS): The entire air traffic control system, directing all of this activity. It schedules resources, manages traffic, resolves conflicts, and ensures safety.

## System Privilege Layers

Inside a modern computer, different parts of the system operate at various permission levels. Some components can communicate directly with the hardware, while regular applications run in a safer, restricted environment. This separation is intentional and helps prevent conflicts and security issues.

- **Kernel space**: The privileged, locked-down core of the OS. This is where the kernel, the part of the operating system that directly manages hardware and system resources, runs. It has unrestricted access to the CPU, memory, storage, and all hardware components.
- **User space**: Where all standard applications run. Applications in the user space are deliberately prevented from accessing hardware directly. Whenever they need to open or save a file, play a sound, or connect to Wi-Fi, they must make a system call and request that the kernel act on their behalf.

## Operating System Duties

| OS Responsibility      | What the OS Does                                                                                                                                                                               | Example                                                                                                                            |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Process Management     | Creates, schedules, prioritizes, and terminates running programs. The OS decides how much CPU time each process gets, making multitasking feel seamless                                        | Opening multiple apps, like your browser, music player, and social media, without your computer freezing                           |
| Memory Management      | Allocates RAM to processes, protects the app's memory from other processes, and reclaims memory when apps are closed. When RAM runs low, the OS uses virtual memory to keep your system stable | Opening multiple app at once, the OS allocates RAM to each one and keeps them isolated so they don’t interfere or crash each other |
| File System Management | Organizes files into directories, handles naming, paths, permissions, metadata (name, size, type, timestamps)                                                                                  | Creating a new folder, saving a photo, or setting a file to "read only"                                                            |
| User Management        | Handles multiple user accounts, authentication, and permissions to determine who can access what                                                                                               | Logging in with your password and keeping your files inaccessible to other user accounts                                           |
| Device Management      | Loads drivers and provides a universal interface (hardware abstraction layer), so apps can say “print this” or “play this sound”                                                               | Plugging in a new mouse, printer, or external hard drive and having it work immediately                                            |

## Operating System Security

It is important to understand that every OS also acts as a security foundation. Before any antivirus, firewall, or security tool is introduced, the OS is already enforcing protections in the background, some of which we covered above.

At a basic level, your operating system handles

- **Authentication**: Verifies who you are through login passwords and biometrics
- **Permissions**: Controls exactly what each user and app is allowed to read, write, or execute
- **Isolation**: Keeps every process in its own protected box (kernel/user space separation)
- **System Protection**: Safeguards critical system files and settings from unauthorized changes

## OS Interfaces

### Graphical User Interface

The GUI is what you're most likely used to interacting with. It provides a graphical representation of all the information you want to access on your computer. Think of folder icons, windows for your applications, and menus for settings. We can imagine the analogy of using a navigation application. You tap an icon of the place you want to visit, and the app generates directions for you, eliminating the need for typing.

### Command-line Interface

The CLI is where you enter specific text-based commands to retrieve or manipulate information. Instead of clicking on icons, you tell the computer exactly what you want using words and syntax that the system understands. This gives you far more precision, control, and speed, especially for advanced tasks, but it requires familiarity with the commands. Back to the maps analogy. Using the CLI is like entering the exact GPS coordinates of your destination. It’s direct and extremely accurate, but only if you know the correct information to type.

## The Operating System Landscape

| Operating System Type | Primary Use Case                                         | Key Characteristics                                               |
| --------------------- | -------------------------------------------------------- | ----------------------------------------------------------------- |
| Desktop               | Personal computers, daily work, gaming, content creation | Rich graphic interface, runs many apps at once, user-focused      |
| Server                | Web hosting, databases, cloud services, back-end         | Headless (no GUI), maximum uptime, multi-user, remote access      |
| Mobile                | Smartphones and tablets                                  | Touch-based UI, power efficient, always connected, app sandboxing |
| Embedded              | Appliances, cars, IoT devices, smart TVs, routers        | Tiny footprint, runs on limited hardware                          |
| Virtual/Cloud         | Lab machines, containers, cloud instances                | Lightweight, scalable, rapid deployment                           |

## Real World Operating Systems

### Desktop

- **Windows**: The most widely used operating system on personal computers  
  _Windows 10 (end-of-life), Windows 11_
- **macOS**: Apple's desktop OS, known for its polished GUI and integration with other Apple devices  
  _Sonoma (14), Sequoia (15), Tahoe (26)_
- **Linux**: Not a single OS but a family of open-source operating systems called distributions  
  _Ubuntu, Debian, Fedora_

### Server

- **Windows**: Used in large networks, data centers, and corporate environments  
  _Server 2016, 2019, 2022, 2025_
- **Linux**: The vast majority of web servers, trusted for its reliability and open-source nature  
  _Ubuntu Server, Debian, CentOS, Red Hat_
- **Unix**: Large enterprises, finance, telecom, government  
  _IBM AIX, Oracle Solaris_

### Mobile

- **Android**: The most widely used mobile OS, which runs on phones, tablets, and smart devices  
  _Android 14 - 16, Manufacturer versions_
- **iOS**: Apple's mobile OS running on iPhones, iPads, and other devices  
  _iOS 17, 18, 26_

### Embedded and IoT Devices

- **Embedded Linux**: Specialized OS built into devices with dedicated functions  
  _OpenWrt, Ubuntu Core, Yocto Project_
- **Real-Time OS**: Designed for apps where tasks need guaranteed response times (aircraft controls)  
  _FreeRTOS, VxWorks, QNX_

### Virtual and Cloud

- **Cloud/VM**: Massive data centers that host websites, apps, and streaming services  
  _Ubuntu LTS, Amazon Linux, Rocky Linux_
- **Container-optimized**: Lightweight alternatives to VMs that package just the app and its dependencies  
  _Alpine Linux, Bottlerocket AWS, Flatcar Linux_
