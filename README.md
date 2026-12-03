# PASSFORGE

Client-side password strength checker with a cybersecurity look. Type a password to see its entropy, estimated crack times, and findings (common passwords, dictionary words, leetspeak, sequences, keyboard walks, repeats, years). If it is weak, the forge rebuilds stronger passwords from your own words using case mixing, smart leetspeak, separators, numbers and symbols, with copy buttons.

Nothing is sent anywhere or stored. One static HTML file, no dependencies, and a CSP that blocks all network connections (`connect-src 'none'`).

MIT License.
