# Welcome to the CPL Wiki!

This guide will help you set up your development environment for CPL projects.

`Ensure you have administrator privileges when installing packages`

## 1. Node.js Setup

### Step 1: Uninstall Existing Node.js (if applicable)
Before installing a new version, remove any existing Node.js installations to prevent conflicts.

### Step 2: Download and Install Node.js Standalone
1. Download the Node.js v18.20.7 standalone package:
   - [Node.js v18.20.7 (Windows x64)](https://nodejs.org/dist/v18.20.7/node-v18.20.7-win-x64.zip)
2. Extract the ZIP file to:
   - `C:\Program Files\node-v18.20.7-win-x64`

### Step 3: Configure Environment Variables
Add the following system environment variables:

| Variable | Value |
|----------|-------|
| `NODEJS_MODULES` | `C:\Program Files\node-v18.20.7-win-x64\node_modules` |
| `NODEJS_NPM` | `C:\Program Files\node-v18.20.7-win-x64\node_modules\npm` |
| `NODEJS_HOME` | `C:\Program Files\node-v18.20.7-win-x64` |

Append to your `Path` environment variable:
```
C:\Program Files\node-v18.20.7-win-x64
```

### Step 4: Verify Installation
Open a command prompt and run:
```bash
node -v
```
Expected output: `v18.20.7`

```bash
npm -v
```
Expected output: `10.8.2`

---

## 2. Angular Setup

### Step 1: Install Angular CLI
Run the following command as administrator:
```bash
npm install -g @angular/cli@15
```

### Step 2: Verify Installation
Confirm Angular CLI is installed correctly:
```bash
ng v
```

Expected output:
```
Angular CLI: 15.2.11
Node: 18.20.7
Package Manager: npm 10.8.2
OS: win32 x64
```

---

