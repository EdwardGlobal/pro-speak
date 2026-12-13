# UX & Interaction Feel · Trace from Input to Outcome

Press, visible feedback, and task completion are three distinct timestamps. Record them separately to pinpoint where the user gets stuck.

## "Clicked, Nothing Happened"

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Feels sluggish | Perceived latency | Measure time from input to the first meaningful visual frame | Measuring only API response time |
| Feels unresponsive | Micro-interaction | Both mouse and keyboard show clear press and release states | Styling hover only |
| Page jumps around | Skeleton | Placeholder matches real layout and exits cleanly on failure | Infinite skeleton spinner |
| Bookmarking feels slow | Optimistic UI | Reversible actions update immediately, rolling back with explanation on failure | Showing success early for irreversible actions |
| Rapid clicks fire multiple times | Pending state | Rapid clicks produce exactly one intended effect | Only changing button color |
| Responses arrive out of order | Stale response | Let an older request return late; UI still reflects the latest choice | Overwriting by arrival order |

## "Too Many Options"

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Overwhelming at first glance | Progressive disclosure | Primary path is direct; low-frequency items remain discoverable | Hiding required fields |
| Don't know where to click | Information scent | Link/button copy alone lets users predict the destination | Naming every entry "More" |
| Have to re-pick every time | Sensible defaults | Safe defaults for new users; preserve choices for returning users | Auto-opting users into consent |
| Only learn about errors at the end | Inline validation | Pinpoint the errored field while preserving all other inputs | Clearing the form on submit |
| Clicked by mistake | Undo | Action can be reverted and verified in persistent state | Fake undo that only mutates UI state |

## Continuity

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Lost my spot in the list | Scroll restoration | Returning from detail restores previous filter and scroll position | Jumping back to the top |
| Jarring jump | Spatial continuity | Expand and collapse anchor to the same origin element | Flying in from random directions |
| Dragging lags | Frame pacing | Record long frames during drag on target hardware | Reporting only average FPS |
| Can't stop an animation | Interruptibility | Reverse action takes over immediately from the current position | Queuing animations until finish |
| Makes me dizzy | Reduced motion | State remains clear with reduced-motion enabled | Forcing parallax effects |

## Game & Motion Feel

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Can't jump right after leaving ledge | Coyote time | Test jumps inside grace window, on boundary, and just past expiry | Allowing infinite mid-air jumps |
| Pressed jump just before landing | Input buffering | Early input is consumed at most once within the buffer window | Re-firing stale inputs repeatedly |
| Hits lack weight | Hitstop | Verify pause target, duration, and input recovery frame-by-frame | Freezing menu timers too |
| Impact is hard to read | Impact frame | Key pose aligns on the exact contact frame | Full-screen strobe flashing |
| Movement feels like ice | Deceleration | Measure stopping distance from fixed initial speed on release | Distance changing with frame rate |
| Camera feels floaty | Camera damping | Record catch-up and settle time after rapid direction reversals | Persistent oscillation |

## Re-Verification Combos

| Plain Language | Technical Term | Checkable Practice | Anti-Pattern |
|---|---|---|---|
| Flaky network | Retry | Disconnect and reconnect; draft is preserved with no duplicate records | Infinite automatic resending |
| Keyboard trapped | Focus return | Closing a modal returns focus to the trigger or a logical fallback | Dropping focus to top of page |
| Mis-taps on mobile | Target spacing | Verify adjacent hitboxes on a real touch device | Checking only icon size |
| Stale after backgrounding | Resume | Re-sync with authoritative state upon foregrounding | Keeping stale success banners |
| Happens only occasionally | Replay | Preserve input timing, device info, and reproduction steps | Saving only the final screenshot |
