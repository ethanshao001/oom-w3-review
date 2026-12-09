# OOM W3 — temporary visual review (read-only evidence)

Static evidence bundle for independent visual review. **Not** the production site: no code, no credentials,
no configuration. Candidate branch `feat/w3-review-shell`, commit `622d320611e8af2d66578766cd4354231a7e51f1`
(recording made at `930c1b6`; only fail-closed routing changed since, CSS hash `a31e3e6169` unchanged).
Captured 2026-12-09 00:46 PST (UTC−08:00) on a local WordPress 7.1.5 / PHP 8.3.37 instance.

Photograph: candidate #1 (CC0, Khürt Williams) used as a technical candidate only — not approved as the
final OOM hero image. No people shown are OOM contributors.

## Evidence index

| ID | File | CSS viewport | Dimensions / bytes | SHA-256 | Status |
|---|---|---|---|---|---|
| E-390-STILL-01 | [media/E-390-STILL-01.png](media/E-390-STILL-01.png) | 390 × 844 @2x | 780 × 1688 · 448,504 | `ba8ec9215a59967070c01e33c99a69ac43ed2821e25a6adc8003f67857022456` | PASS |
| E-390-MOTION-01 | [media/E-390-MOTION-01.mp4](media/E-390-MOTION-01.mp4) | 390 × 844 @2x | 840 × 1760 · 188,976 · 30 fps | `10ea22ddbc211f73b47c58f34115a858ab078987d9c2b03d41a691ab057fd6cb` | PASS |
| E-390-FRAME-0 | [media/frame-0s.png](media/frame-0s.png) | 390 × 844 | 833,191 | `1941d9048be286de4a81324938b546ee86567fe1550c53ef159d41d3531fadfd` | PASS |
| E-390-FRAME-150 | [media/frame-0_15s.png](media/frame-0_15s.png) | 390 × 844 | 834,903 | `183b8093387c037e411d700ca5bba95bf75df8087b2a353d97177d83d699d284` | PASS |
| E-390-FRAME-350 | [media/frame-0_35s.png](media/frame-0_35s.png) | 390 × 844 | 835,069 | `1fec8895a81d7abcd8a412f0470ab1efcec1b3050096dc3a9f3d4a6c1745c987` | PASS |
| E-390-FRAME-700 | [media/frame-0_70s.png](media/frame-0_70s.png) | 390 × 844 | 835,161 | `ae24af8365745dc77877ecf909cba0f8244864e531aec63781372fb82262f84a` | PASS |

## E-390-STILL-01 · 390 px layout

![W3 review page at 390 CSS px](media/E-390-STILL-01.png)

## Entrance key frames

Frames are extracted from the recording itself (`ffmpeg -ss`), not re-rendered mockups.

| t = 0 ms | t = 150 ms | t = 350 ms | t = 700 ms |
|---|---|---|---|
| ![t=0](media/frame-0s.png) | ![t=150](media/frame-0_15s.png) | ![t=350](media/frame-0_35s.png) | ![t=700](media/frame-0_70s.png) |

## Not verified

- Physical-device touch targets — NOT VERIFIED (no iOS/Android hardware).
- Production host behaviour — NOT RUN (production untouched, zero writes).
- Expanded navigation interaction video — not included; the grid layout is the selected direction.
