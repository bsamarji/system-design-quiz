# system-design-quiz

[![Crates.io](https://img.shields.io/crates/v/system_design_quiz.svg)](https://crates.io/crates/system_design_quiz)
[![GitHub Releases](https://img.shields.io/badge/GitHub-Releases-blue)](https://github.com/bsamarji/system-design-quiz/releases)
[![Build Status](https://github.com/bsamarji/system_design_quiz/workflows/CI/badge.svg)](https://github.com/bsamarji/system_design_quiz/actions)
[![License](https://img.shields.io/badge/License-MIT-blue)](./LICENSE-MIT)

## Purpose

This command-line quiz helps you practise reasoning through distributed systems trade-offs as you prepare for system design interviews.

Each question gives you a scenario and asks you to make a decision. How would you keep a ticketing service from selling the last seat twice when its regions lose contact? After you answer, the quiz explains the reasoning. At the end, it highlights topics to revisit based on the questions you missed.

If you're new to system design, I recommend starting with the [System Design Primer](https://github.com/donnemartin/system-design-primer). It was my introduction to the subject and the inspiration for this quiz.

## Quickstart

```sh
# Install the app
cargo install system-design-quiz

# Run the app and test your knowledge!
sdquiz
```

## Demo

[![Watch the system-design-quiz terminal demo](https://asciinema.org/a/27KS0yfmXlctYNpV.svg)](https://asciinema.org/a/27KS0yfmXlctYNpV)

## Installation

### Cargo

If you have Rust 1.98.1 or later, the recommended way to install the quiz is from crates.io.

```sh
cargo install --locked system-design-quiz
```

### Prebuilt binaries

1. Open the [latest GitHub release](https://github.com/bsamarji/system-design-quiz/releases/latest) and expand **Assets**.
2. Download the archive for your system. For macOS, choose an `apple-darwin.tar.xz` archive. For Linux with glibc, choose `unknown-linux-gnu.tar.xz`. Both come in `aarch64` (ARM64, including Apple Silicon) and `x86_64` (Intel or AMD) builds. For Windows x64, choose `x86_64-pc-windows-msvc.zip`.
3. Extract the archive and move `sdquiz` (`sdquiz.exe` on Windows) to a directory on your `PATH`. Open a terminal and run `sdquiz`.

### Package manager and installers

**Homebrew**

```sh
brew install bsamarji/tap/system-design-quiz
```

**macOS or Linux shell**

```sh
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/bsamarji/system-design-quiz/releases/latest/download/system-design-quiz-installer.sh | sh
```

**Windows PowerShell**

```powershell
powershell -ExecutionPolicy Bypass -c "irm https://github.com/bsamarji/system-design-quiz/releases/latest/download/system-design-quiz-installer.ps1 | iex"
```

On Windows, you can also download and run the [MSI installer](https://github.com/bsamarji/system-design-quiz/releases/latest/download/system-design-quiz-x86_64-pc-windows-msvc.msi).

After installation, open a new terminal and run `sdquiz` to start the quiz.

## User Information

The quiz saves your answers and your place on this device as you go. When you return, the welcome screen shows your progress so you can pick up where you left off.

Your first answer to each question is final for that attempt. You'll immediately see your choice, the correct answer, and an explanation. You can revisit answered questions to review the feedback.

Press `n` on the last question to see your results. If you skipped any questions, the quiz shows how many remain. Once every question has an answer, the summary shows your score, percentage, letter grade, and any topics to review.

### Key Bindings

| Key | Action |
| --- | --- |
| `Enter` | Start or resume the quiz from the welcome screen. |
| `a`–`d` | Submit your answer. |
| `n` | Move to the next question, even if you leave the current one unanswered. |
| `p` | Go back one question. From the summary or unanswered screen, return to the last question. |
| `u` | From the unanswered screen, jump to the first question you skipped. |
| `r` | From the welcome or summary screen, immediately clear your saved answers and start again. |
| `q` or `Ctrl+C` | Quit the quiz. |

## Issues

- [Report a bug](https://github.com/bsamarji/system-design-quiz/issues/new?template=bug_report.md). Include your operating system, the steps you took, what happened, and what you expected. If a quiz answer looks wrong, quote the question and explain which answer you expected.
- [Suggest a feature](https://github.com/bsamarji/system-design-quiz/issues/new?template=feature_request.md). Describe the problem you'd like to solve and give an example of how you'd use the feature.
