# Security policy

Parallax Labs builds teaching tools, some of which monitor networks or run
sandboxed attacks. If you find a security problem, especially anything that
could let sandboxed tooling reach a real network, please report it privately.

## How to report

Use GitHub's **private vulnerability reporting**: open the affected repo, go to
the **Security** tab, and choose **Report a vulnerability**. Please do not open
a public issue for security problems.

Include what you found, how to reproduce it, and which version or commit.

## What to expect

This is an independent, volunteer-run project. Reports are read and
acknowledged as soon as practical, usually within a week.

## Scope

- Sandbox escapes (RED tooling reaching anything outside the sandbox) are the
  highest priority.
- Any path by which real network or student data could end up in a repo or
  leave a station.
