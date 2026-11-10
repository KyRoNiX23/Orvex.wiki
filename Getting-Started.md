# Getting Started

Welcome to **Orvex**!

This guide will help you set up the development environment, download the source code, and launch the project for the first time.

## 1. Prerequisites

Before working with Orvex, make sure you have the following tools installed:

| Tool | Purpose |
|---|---|
| Unity Hub | Manage Unity installations and projects |
| Unity Editor | Open and run the game |
| Visual Studio / VS Code | Edit C# scripts |
| Git | Clone and manage the repository |

**Unity Version:** Use the version specified in `ProjectSettings/ProjectVersion.txt`.

To check the required version, open the file and look for:

```text
m_EditorVersion: 6000.x.xf1
```

Always prefer the exact version specified by the project.

## 2. Clone the Repository

Open a terminal and run:

```bash
git clone https://github.com/dpotapow1234-cpu/Orvex.git
```

Navigate to the project directory:

```bash
cd Orvex
```

Alternatively, download the repository as a ZIP archive from GitHub.

## 3. Open the Project

1. Launch Unity Hub.
2. Select **Add → Add project from disk**.
3. Navigate to the cloned Orvex directory.
4. Select the project folder.
5. Open it using the required Unity Editor version.

Unity may take some time to import assets and generate project files during the first launch.

## 4. Project Structure

The project uses a modular structure to separate gameplay systems and supporting resources.

A typical Unity project layout:

```text
Orvex/
├── Assets/
│   ├── Scripts/
│   │   ├── World/
│   │   ├── Blocks/
│   │   ├── Player/
│   │   ├── Mods/
│   │   └── Core/
│   ├── Prefabs/
│   ├── Materials/
│   ├── Textures/
│   ├── Scenes/
│   └── Tests/
│
├── Packages/
│   └── manifest.json
│
├── ProjectSettings/
│
└── .github/
    └── workflows/
```

The exact structure may evolve as development continues.

## 5. Run Orvex

After Unity finishes importing the project:

1. Open the main game scene from `Assets/Scenes/`.
2. Check that the required assets and packages are available.
3. Press the **Play** button in Unity Editor.
4. Check the Console window for errors.

If the main scene is not immediately obvious, inspect the available scenes and their names.

## 6. Build the Game

To create a standalone build:

1. Open **File → Build Profiles**.
2. Select the desired platform.
3. Configure the build settings.
4. Ensure the required scenes are included.
5. Click **Build**.

Orvex currently uses GitHub Actions to automate project validation, testing, and Windows builds.

See [Workflows](Workflows) for more information.

## 7. Troubleshooting

### Unity version mismatch

**Problem:** Unity reports that the project was created with a different version.

**Solution:** Install the version specified in `ProjectSettings/ProjectVersion.txt`.

### Missing packages

**Problem:** Unity reports missing or unresolved packages.

**Solution:**
1. Open Window → Package Management → Package Manager.
2. Check the project dependencies.
3. Allow Unity to resolve packages.
4. Restart the Editor if necessary.

### Compilation errors

**Problem:** Scripts fail to compile.

**Solution:**
1. Open the Console window.
2. Find the first compilation error.
3. Check the referenced script and line number.
4. Resolve errors before attempting a build.

### Build failures

**Problem:** GitHub Actions or Unity fails to build the game.

**Solution:** Check the build logs, Unity version, platform modules, and project configuration.

## 8. Next Steps

Once the project is running, explore the development documentation:

- [World Generation](World-Generation)
- [Blocks & Items](Blocks-and-Items)
- [Mods System](Mods-System)
- [Modding](Modding)
- [Developer Guide](Developer-Guide)
- [Workflows](Workflows)

---

**You're ready to explore Orvex!**

*Explore. Create. Expand.*