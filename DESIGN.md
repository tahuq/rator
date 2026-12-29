# rator design notes

These design notes explain why rator keeps its dotdot sort report sorted, small and free of runtime dependencies.

Goal: dotdot sort for file paths. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Windows accepts both slashes but some APIs only one, so this case is handled explicitly.
