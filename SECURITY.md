# Security Policy

This is a personal open-source project, maintained best-effort.

## Reporting

Please do not open a public issue for security problems. Use GitHub's
private vulnerability reporting on this repository (Security tab →
"Report a vulnerability") if available, or contact the maintainer
through GitHub.

## Scope notes

- The native-messaging bridge (`firefox-neovim/native/`) talks to
  Hyprland IPC on the local machine. Reports about it executing
  unintended commands are in scope.
- The installer writes to `~/.local/share/firefox-neovim` and registers
  a native-messaging host. Review `install/setup.sh` before running it,
  as with any installer.
- Never share your Firefox profile, cookies, or session data in issues.
