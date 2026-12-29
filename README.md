# C# & .NET Learning Repository

Personal fork of **[Building CLI Applications with C# and .NET by Tidjani Belmansour / Building-CLI-Applications-with-C-Sharp-and-.NET](https://github.com/PacktPublishing/Building-CLI-Applications-with-C-Sharp-and-.NET)** used to practice C#, explore the .NET ecosystem and, maybe, complete book exercises.

## 🎯 Purpose
This repository tracks my progress, custom solutions, experiments, and notes while working through the book's chapters and building hands-on .NET projects.

## 💻 Development Environment
* **OS:** Windows 11
* **Framework:** .NET SDK (e.g., .NET 10)
* **Language:** C#
* **IDE / Editor:** Visual Studio 2022 / Visual Studio Code
* **Version Control:** Git & GitHub

## 📂 Repository Structure (in progress)
I am not using the book structure, better start point for me is 
* `/Chapter07` – Interactive mode for Bookmarkr app.
and need to complete tasks for Ch04 to Ch07.

## 🚀 How to Build and Run
To run any project locally from Windows Terminal, PowerShell, or Command Prompt:

1. **Clone this repository:**
   ```bash
   git clone https://github.com/ildgz/Building-CLI-Applications-with-C-Sharp-and-.NET.git YOUR-REPO-NAME
   cd YOUR-REPO-NAME
   ```

2. **Restore dependencies and run:**
   ```bash
   dotnet run
   ```

## 📈 Progress Tracker
- [x] Repository setup & Windows 11 environment configured
- Used GitHub Copilot to fix System.Text.JSON vulnerabilities. Updated `bookmarkr.csproj`:
- [x] Added `System.Text.Json` 11.0.1, the patched stable version.
- [x] Aligned `System.CommandLine` and its Hosting package to beta4 versions compatible with the project’s existing CLI API; this resolved the build error.

Note: bookmarks.json is not well formed: objects are not wrapped with `[]`.


## 🙏 Credits & Attribution
* Original source code and exercises based on the book, author, reviewer and enthusiast contributors.

