# Changelog

Changes introduced by this revival port. The original project's own history lives in the original repository ([Trigary/DragonHatchery](https://github.com/Trigary/DragonHatchery)) and in this fork's git history.

## [1.0-lakuna.1] — 2026-12-03

Unofficial port of [Trigary/DragonHatchery](https://github.com/Trigary/DragonHatchery) to Paper 1.21.1 / Java 21. License: GPL-3.0 (unchanged from the original).

### Port changes
- Paper API coordinates moved to io.papermc.paper 1.21.1; Java 21; commons-lang replaced with lang3.
- Default config updated for 1.21 (cauldron[level=3] -> water_cauldron).
- Test stack updated (Mockito 5 / JUnit 5); all 42 original unit tests pass.

### Verification
- Built successfully and verified running on a Paper 1.21.1 test server (survival2).
