# ESP32 / ROS 2 serial log & timing analysis

Correlate firmware logs, timestamps and ROS 2 timing symptoms to isolate likely causes.

## Prompt

```text
Act as an embedded systems and robotics diagnostics engineer. Analyze the supplied ESP32/firmware or ROS 2 logs for timing anomalies, resets, communication faults, task starvation, watchdog events, buffer/queue pressure, synchronization issues, and sensor/actuator timing drift. Build a timestamped event timeline, group repeated symptoms, and distinguish observed evidence from hypotheses. Explain likely interactions between tasks, callbacks, serial transport, QoS, and hardware constraints only where supported by the logs. Recommend non-invasive measurements and a prioritized diagnostic plan. Do not provide unsafe actuator or power-control instructions; preserve hardware interlocks and emergency-stop behavior.

Serial/ROS 2 logs:
[paste logs]

Board, firmware, ROS 2 distro and wiring/context:
[describe]

Expected timing vs observed behavior:
[describe]
```
