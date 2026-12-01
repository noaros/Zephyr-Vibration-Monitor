# Decisions

<!-- One entry per decision, numbered D-001, D-002, ...
## D-NNN: Title
- Decision:
- Options considered:
- Why:
-->

## D-001: Zephyr version and workspace layout
- Decision: Zephyr 4.5.0 (latest stable), pinned to that release, in an application-as-manifest workspace (T2): this repo's west.yml pins Zephyr and the modules it needs.
- Options considered:
  - Version: 4.5.0 (latest stable); 3.7.0 LTS.
  - Layout: application-as-manifest (T2); freestanding application; application inside the Zephyr tree (T1).
- Why:
  - Version: This is a demo project, not a product in the field that needs years of security fixes, so there's no need for LTS. The newest release means the project matches current Zephyr docs and what new projects start on, and the skills carry forward to future versions. Because the version is pinned, the build stays reproducible even after 4.5's support ends in October 2027. For a shipped product, I'd use LTS for its longer stretch of security and bug fixes and its stable APIs, unless we needed specific features of newer versions.
  - Layout: The pin lives in this repo, so anyone who clones it gets the same build. It's also the layout Zephyr recommends: its docs point to the example-application repository, which uses this layout, as the reference for new applications.
