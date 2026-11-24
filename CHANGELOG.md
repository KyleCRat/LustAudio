# Changelog

## [Unreleased]

### Fixed

- Stop lust audio immediately on player death and when a tracked lust buff
  ends. When the buff is hidden, limit playback to its last known expiry or
  the standard 40-second duration.

## [12.1.5-12] - 2026-10-06

- Updated for WoW 12.1.5.

## [12.1.0-11] - 2026-08-26
- Re-armed lust detection when a loading screen finishes so entering a dungeon
  or changing zones cannot leave detection paused
- Preserved silent post-load initialization so existing lust lockouts never
  trigger playback during a world transition
