> For AI agents: the complete documentation index is available at /en/llms.txt, the full documentation bundle is available at /en/llms-full.txt.

# Shiye: turn quick captures into actionable tasks

[Project README and source](https://github.com/rockbenben/shiye)

## First use

Run the platform-specific startup script (Windows: 启动.cmd). Requirements and shutdown steps are in the project instructions.

1. Capture a concrete task, such as Reply to the client tomorrow morning.
2. Review its generated title, time and source. Blue denotes AI-authored or inferred content; confirm the deadline independently.
3. Find tasks in Today or by source; reschedule, remind or complete. Multi-select related tasks for batch operations.
4. Set a noncritical reminder a few minutes ahead to validate the runtime and time zone.

## Self-hosting and data

Set separate SHIYE_ADMIN_TOKEN and SHIYE_DEVICE_TOKEN values in Docker, configure the time zone, and ensure only one service writes to the same data/ directory. Follow the repository instructions for LAN and paired devices. Test model calls, saved records and reminder delivery separately using nonsensitive tasks.
