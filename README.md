# Smart Paste

## AI-Aware Variable Resolution During Paste

Smart Paste is a desktop utility that detects unresolved variables inside copied AI-generated text and converts them into an interactive form during paste.

Instead of manually editing placeholders after pasting, Smart Paste prompts for values automatically and inserts the completed content directly into the active application.

---

# What Problem Does It Solve?

AI-generated text frequently contains placeholders like:

* name
* company
* date
* order IDs
* URLs
* emails

Users currently need to:

* Paste the text
* Find every placeholder
* Replace values manually
* Check for missed variables

This is repetitive and error-prone.

Smart Paste removes that workflow.

---

# How It Works

1. Copy AI-generated text containing variables
2. Paste normally using keyboard shortcuts
3. Smart Paste detects unresolved placeholders
4. A popup appears near the cursor
5. Enter values
6. Press Enter
7. Final rendered content is pasted automatically

---

# Example

Copied text:

Hello {{name}},

Your order {{order_id}} ships on {{date}}.

After paste:

* Name → John
* Order ID → A1932
* Date → Tomorrow

Final result:

Hello John,

Your order A1932 ships on Tomorrow.

---

# Key Features

## System-Wide Support

Works anywhere text can be pasted:

* Browsers
* IDEs
* Email clients
* Chat apps
* Terminals
* Documents

## Keyboard-First Workflow

Designed for speed:

* Tab between fields
* Enter to submit
* Escape to cancel

## Lightweight

Fast startup and minimal resource usage.

## Local-First

Clipboard data is processed locally on-device.

---

# Supported Variable Format

Smart Paste detects placeholders using a simple variable format:

* {{name}}
* {{company}}
* {{date}}

---

# Supported Platforms

## Initial Release

* Linux

## Planned

* macOS
* Windows

---

# Privacy

Smart Paste:

* Does not upload clipboard contents
* Does not store paste history by default
* Processes data locally

---

# Current Limitations

Initial versions focus on:

* Plain text only
* Keyboard-driven workflows
* Simple placeholder replacement

Rich text formatting and advanced template systems may be added later.

---

# Product Philosophy

Smart Paste should feel:

* Native
* Invisible
* Instant

The goal is not to replace the operating system’s paste behavior, but to augment it with structured variable resolution.
