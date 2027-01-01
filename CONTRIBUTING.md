# Contributing to Karnaugh Studio

Thank you for your interest in contributing to **Karnaugh Studio**!

## Tech Stack

- Rust (2024 edition) native desktop application using `eframe` / `egui` 0.31

## Getting Started

1. Fork the repository and create a topic branch from the default branch:
   ```bash
   git checkout -b feat/your-feature
   ```
2. Set up your local development environment:
   ```bash
   cargo build
   ```
3. Run verification before opening a pull request:
   ```bash
   cargo test
   ```

## Guidelines

- Ensure Gray-code Karnaugh Map toroidal wrapping and 2/3/4-variable minimization remain exact across edge cases.
- Keep pull requests focused on a single logical change.
- Follow existing formatting and lint conventions in the repository.
- Add or update tests whenever you fix a bug or introduce new behavior.
