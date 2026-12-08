---
title: DreamBase Vault Setup
type: guide
tags:
  - obsidian
  - vault
  - setup
updated: 2026-12-08
---

# DreamBase Vault Setup

You can copy DreamBase into an existing Obsidian vault or use the established shell helper below to create a new vault.

## Manual Setup

1. Copy `content/templates/` into the vault.
2. Copy `content/prompts/` into the vault.
3. Copy `.obsidian/` if you want the supplied Templater and Dataview configuration.
4. Open the vault in Obsidian.

## `makeobsvault` Helper

This function is user documentation. It is intentionally not stored as an executable repository script.

```bash
function makeobsvault() {
  if [ -z "$1" ] || [ -z "$2" ]; then
    echo "Usage: makeobsvault <vault-name> <dreambase-repo-dir>"
    echo "Example: makeobsvault MyVault ~/path/to/Dreambase"
    return 1
  fi

  VAULT_NAME="$1"
  DB_REPO="$2"

  echo "📁 Creating Obsidian Vault: $VAULT_NAME"
  mkdir -p "$VAULT_NAME"/{content,resources/img,src}
  mkdir -p "$VAULT_NAME"/content/{certificates,comments,exercises/{questions,answers},knowledgebase/{atoms,how_to,journal_logs,transcripts/{meetings,video_tutorials}},prompts,templates}

  echo "📄 Copying templates & prompts..."
  cp -R "$DB_REPO/content/templates"/* "$VAULT_NAME/content/templates/"
  cp -R "$DB_REPO/content/prompts"/* "$VAULT_NAME/content/prompts/"

  echo "⚙️ Copying Obsidian config & plugins..."
  cp -R "$DB_REPO/.obsidian" "$VAULT_NAME/.obsidian"

  echo "✅ Vault '$VAULT_NAME' created successfully with Dreambase templates and config."
}
```

Run it with:

```bash
makeobsvault MyVault ~/path/to/Dreambase
```

- `vault-name` is the new vault directory, created in the current directory.
- `dreambase-repo-dir` is the root of the cloned DreamBase repository.
