# ConfigGuard

AI-powered configuration drift reviewer. Paste your dev and prod configs — Claude analyzes the differences and flags security risks, mismatches, and unexpected values.

## Features

- Side-by-side dev vs. prod config editor
- Supports `.env`, YAML, JSON, TOML, INI, and more
- Load configs directly from file
- Findings categorized as **critical**, **warning**, **info**, or **safe**
- Per-finding diff view with recommendations
- Powered by the Claude API (Anthropic)

## Usage

1. Open `config-reviewer.html` in your browser
2. Enter your [Anthropic API key](https://console.anthropic.com)
3. Paste your dev and prod configs into the panels
4. Select the config format (or leave on Auto-detect)
5. Click **Analyze Configs**

## Requirements

- A modern browser
- An [Anthropic API key](https://console.anthropic.com)

## Notes

Your API key is used only in-browser to call the Anthropic API directly. It is never stored or sent to any third party.
