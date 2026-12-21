# Herdr fan-out

Run inside an hc terminal (`$HC_TERMINAL_ID` set), so seats are your children.

1. `RUN=$(mktemp -d /tmp/skills-review.XXXXXXXX)`; each report goes to `$RUN/r<N>/<role>.md`.
2. Launch seats in parallel with `hc run --bg --json --cwd <dir> <template> "<brief>"` and record each `.address`. For round 2, send to a seat that is still alive: `hc send --wait <addr> "<brief>"`.
3. Wait with `hc wait --children all`. It also returns when a seat sends you a message: read it, then wait again until no seat is `working`. A seat that finished without its report makes the review incomplete, never `PASS`.
