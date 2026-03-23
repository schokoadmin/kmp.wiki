# KMP – Kirby Master Package Wiki

> **Project by Schokoladenseite.net** | 2025–2026

This wiki covers everything you need to know to work with the Kirby Master Package (KMP) —
whether you're a developer setting up the project locally, or a stakeholder wanting to
understand how the project is structured and deployed.

---

## Table of Contents

1. [What is KMP?](#1-what-is-kmp)
2. [Local Setup – Running the Project](#2-local-setup--running-the-project)
3. [Git Branching Strategy](#3-git-branching-strategy)
4. [Deployment](#4-deployment)
5. [KMP Starter Mode & Setup Wizard](#5-kmp-starter-mode--setup-wizard)
6. [Plugin Notes & Changes](#6-plugin-notes--changes)

---

## 1. What is KMP?

KMP (Kirby Master Package) is a web project built on top of [Kirby CMS](https://getkirby.com/).
It serves two purposes depending on its current state:

| Mode | Description |
|---|---|
| **Starter Package** | A preconfigured base with a Setup Wizard to launch new projects quickly |
| **Active Project** | A fully initialized project, cloned from the Starter Package |

In **Starter mode**, KMP lives at:
👉 https://kirbymasterpack.schokoladenseite.net

It includes a **Project Setup Wizard** (`/tools/setup.php`) that lets you configure and launch
a new project with minimal effort — filling in a short form handles most of the bootstrapping.

> **Note for stakeholders:** Think of KMP as a "project template factory." Instead of building
> every new website from scratch, the team starts from this tested, ready-to-go package.

---

## 2. Local Setup – Running the Project

### Prerequisites

- [Git](https://git-scm.com/) installed
- [DDEV](https://ddev.readthedocs.io/) installed (recommended)
- [Node.js / npm](https://nodejs.org/) installed
- [Composer](https://getcomposer.org/) installed

---

### Step 1 – Clone the Repository
```sh
git clone git@bitbucket.org:schokoladenseite/kirby-master-pack-site.git kirby-master-pack
cd kirby-master-pack
```

---

### Step 2 – Prepare the Project Structure

Run **one** of the following, depending on your environment:

**Option A – Git Bash:**
```sh
bash .local-setup.sh
```

**Option B – Node.js:**
```sh
npm run local-setup
```

This will pull subrepositories (including the `content` directory) and set up the folder structure.

> ⚠️ If the `content` directory is missing after this step, clone it manually:
> ```sh
> git clone git@bitbucket.org:schokoladenseite/kirby-master-pack-content.git content
> ```

---

### Step 3 – Start the Project with DDEV
```sh
ddev start
```

This command:
- Starts the local server
- Runs `composer install` for PHP dependencies
- Runs `npm install` for frontend dependencies

---

### Step 4 – Start the Frontend Dev Server (Vite)
```sh
ddev npm run dev
```

This spins up a Vite dev server that serves assets and auto-refreshes your browser on file changes.

For more details, see the [kmp-vite plugin README](./site/plugins/kmp-vite/README.md).

---

### Step 5 – Verify the Asset Symlink

Make sure the symlink `/public/assets → /assets` exists. Composer usually creates this automatically.
If it's missing, create it manually:

**Windows:**
```sh
cd public && mklink /D assets ..\assets
```

**Linux/Mac:**
```sh
cd public && ln -s ../assets
```

---

### Code Linting

KMP uses two linting tools to maintain code quality:

| Tool | Purpose |
|---|---|
| [stylelint](https://stylelint.io/) | CSS / SCSS |
| [oxlint / oxfmt](https://oxc.rs/docs/guide/usage/linter.html) | JavaScript |

Run linting via CLI:
```sh
ddev npm run css:lint
ddev npm run js:lint
```

> 💡 Install the recommended IDE extensions (e.g. for VS Code) to get real-time linting feedback
> while you write code. Check `.vscode/extensions.json` in the repository for the recommendations.

---

### Kirby CLI (Optional)

The Kirby CLI lets you run Kirby commands from the terminal.

**Install globally (recommended):**
```sh
composer global require getkirby/cli
echo 'export PATH=~/.composer/vendor/bin:$PATH' >> ~/.bashrc
```

> ⚠️ CLI only works on **Linux, Mac, or inside Docker/DDEV**. It does not work on Windows XAMPP.

**Important:** Always pass the host when running CLI commands, otherwise no host config is loaded:
```sh
env KIRBY_HOST=your-project.ddev.site kirby clear:cache pages
```

---

## 3. Git Branching Strategy

KMP uses a structured branching model to separate ongoing development from stable and production code.

### Standard Project Branches

These branches are used once KMP has been initialized as an actual project:

| Branch | Deployed To |
|---|---|
| `master` | **Production** |
| `stage` | **Staging** |
| `dev` | **Development** |

---

### KMP Package Development Branches

These branches are only used while working on the KMP package itself (not on a project launched from it):

| Branch | Deployed To |
|---|---|
| `kmp/master` | **KMP_Master** |
| `kmp/stage` | **KMP_Stage** |
| `kmp/dev` | **KMP_Dev** |

---

### The Incubator Branch

After a new project is launched via the Setup Wizard, it enters an **"incubator"** phase —
it lives on the Schokoladenseite server in a subdirectory while early work begins,
before being moved to its final hosting.

| Branch | Deployed To |
|---|---|
| `incubator` | **Incubator** (Schoko server) |

> ✅ **Cleanup reminder:** Once the project is deployed to its final server, remove the
> `kmp/*` and `incubator` branches, and clean up `bitbucket-pipelines.yml` by removing
> the pipeline steps related to those environments.

---

## 4. Deployment

KMP uses **automated deployment** via [Bitbucket Pipelines](https://bitbucket.org/product/features/pipelines)
and [Deployer](https://deployer.org/).

### Key Configuration Files

| File | Purpose |
|---|---|
| `bitbucket-pipelines.yml` | Defines pipeline steps; maps Git branches to deployment environments |
| `deploy.php` | The Deployer recipe — handles file operations, symlinks, releases, etc. |
| `hosts.yml` | SSH access config and target paths for each deployable environment |

> Each pipeline step includes a `deployment: Production` (or equivalent) option that maps
> directly to a **Bitbucket Deployment Environment**
> (Repository Settings → Deployments).

### KMP-only File

`hosts__after_init.yml` — a ready-to-use hosts config that **excludes** the KMP-specific
deployment entries. The Setup Wizard automatically replaces `hosts.yml` with this file
when a new project is initialized from KMP.

---

## 5. KMP Starter Mode & Setup Wizard

### Overview

Before KMP becomes a project, it runs in **Starter mode** at:
👉 https://kirbymasterpack.schokoladenseite.net

The **Setup Wizard** is available at:
👉 https://kirbymasterpack.schokoladenseite.net/tools/setup.php

The wizard asks for a small set of required inputs (project name, target path, Git repositories, URL)
and then automatically copies the KMP instance, updates configuration, sets up deployment,
and pushes to Git — ready for you to check out and start working immediately.

---

### Prerequisites Before Using the Wizard

Complete the following steps before opening the wizard.
The wizard itself also shows up-to-date instructions when you open it.

> See the full task checklist in Asana:
> https://app.asana.com/0/1205949764342107/1209339119113759

#### 1. Set Up the Subdomain (Incubator Instance)

- Create a subdomain, e.g. `projectname.schokoladenseite.net`
- Point the domain path to: `projectname.schokoladenseite.net/current/public`

#### 2. Set Up the Code Git Repository (Bitbucket)

1. Go to Bitbucket and create a new repository, e.g. `My Project - site`
   > *Try duplicating the KMP repo first — see [Bitbucket's duplication guide](https://confluence.atlassian.com/bbkb/how-to-duplicate-a-bitbucket-cloud-repository-1276870766.html)*
2. Enable Pipelines: `Repository Settings → Pipelines → Settings`
3. Generate SSH keys: `Repository Settings → Pipelines → SSH Keys`
   - Copy the public key to the server: `/var/www/vhosts/schokoladenseite.net/.ssh/authorized_keys`
   - Add the SSH host address and click **Fetch**
4. Set up Deployment Environments: `Repository Settings → Pipelines → Deployment Settings`

   | Environment Type | Environments to Add |
   |---|---|
   | Test | `Development`, `Incubator`, `KMP_Master`, `KMP_Stage`, `KMP_Dev` |
   | Staging | `Staging` |
   | Production | `Production` |

#### 3. Set Up the Content Git Repository

- Create a second repository, e.g. `My Project - content`

#### 4. Run the Setup Wizard

Go to https://kirbymasterpack.schokoladenseite.net/tools/setup.php and fill in the required fields.

---

### Testing the Wizard Locally (DDEV)

To authorize Git from inside the DDEV container, transfer your SSH keys:
```sh
# Transfer all ~/.ssh keys
ddev auth ssh

# Or specify a single key
ddev auth ssh -f c:\Users\User\.ssh\my_priv_key

# Or use the Makefile shortcut
make keys-ddev
```

---

## 6. Plugin Notes & Changes

This section tracks modifications made to third-party plugins used in the project.

---

### kirby-deepl-fields

**Repository:** https://github.com/mountbatt/kirby-deepl-fields

#### Problem
DeepL fields did not support a help text.

#### Fix
The following files were modified to resolve this:

- `site/plugins/kirby-deepl-fields/index.js`
- `site/plugins/kirby-deepl-fields/src/components/DeeplField.vue`

> ⚠️ Keep this in mind when updating the plugin — changes may be overwritten and will need
> to be re-applied manually.

---

*Last updated: 2026*