# Mining prediction

Upstream syncs client mining speed before the first swing through `block.mining-prediction-interval`. It defaults to `0` (disabled). Set it to `1` for the closest match to the former `block.preemptive-mining-speed-sync` option, which this fork no longer has.

The fork adjusts the prediction block in `BukkitServerPlayer.tick`:

- Skip prediction while the dig-packet cooldown is active. The pending flag stays set, so the target is checked once the cooldown ends.
- Keep normal mining speed for custom blocks that break instantly.
- Recheck stationary targets every five ticks, subject to the configured interval, to catch block and tool changes.
- Limit prediction to Java survival players on 1.20.5 and later.
- Keep mining suppressed when spawn protection rejected the dig.

When porting, test the first crack stages when switching from vanilla to custom blocks, instant breaks after a tool swap, and that vanilla mining speed returns when aiming away.
