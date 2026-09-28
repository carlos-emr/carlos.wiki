# Server basics

[Home](Home) / [Technical documentation](Technical-documentation) / [Running CARLOS](System-administration)

New to server administration? Start with the parts and tools you’ll meet when installing and looking after CARLOS.

**For:** Junior technical staff and anyone preparing to run CARLOS themselves.

**Release:** 2026.08 · **Review:** Source reviewed; live checks and screenshots pending.

## The parts you look after

A browser connects over HTTPS to nginx, which passes allowed requests to the CARLOS application running in a private Tomcat service. MariaDB stores structured clinical records; the document store keeps uploaded files. A separate drug reference supports prescribing, and a sandboxed browser renders saved eForms as PDFs. The operating system runs each service with its own account. Knowing which part failed helps you choose the right check.

A *terminal* is a text interface for commands. The prompt may be on your laptop or the server: use `hostname` before a server command if you are unsure. A path starting with `/etc/` names a file on that machine; `sudo` asks for administrator privileges. Read a command's effect before pasting it into a live server. Use a separate test environment for a first attempt at changes.

## First checks

On a Debian-package installation, `sudo carlos-ctl check` reports service, schema, TLS, drug-reference, and backup health. `sudo carlos-ctl status` shows services and timers; `sudo carlos-ctl logs -n 200` shows recent application messages. Run these on the server in a terminal with an account allowed to use `sudo`. A clean check is a starting point; ask clinic staff to confirm their actual task works too.

> **SCREENSHOT NEEDED — OP-SERVER-BASICS:** Capture a terminal on a synthetic release/2026.08 installation showing the command prompt, `hostname`, and a successful `sudo carlos-ctl check`. Hide addresses, tokens, and patient data.

## Related pages
