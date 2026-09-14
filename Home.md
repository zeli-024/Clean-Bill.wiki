# Short intro
**Clean Bill is a lightweight server-side item cleaner and does not need to be on the client.** Item cleaning is performed at intervals with alerts and cleared items are stored in a special storage for retrieval.

Admins can **configure clean up through a plugin style vanilla chest UI** opened with `/cb config` or a config file depending on preference. You should find it easy to navigate with tooltip descriptions if you use the UI.

## Mod features
- Adjustable cleanup interval and countdown
- Add any number of scheduled alert times
- Item-age protection for freshly dropped items
- Unloaded chunk item recognition clearing when they get loaded
- Pause, resume, delay, or start a cleanup whenever
- User friendly config navigation, back ups and restoration

Alerts can appear in chat or as a short action-bar message. On every text alert, the mod can play a note-block or experience sound. Each alert provides clickable chat buttons to either Clean Now or Clean Later.

Alert, countdown, and cleanup-result messages are editable in-game. Formatting supports familiar & color/style codes as well as hex colors such as `<#A27BB5>`. More clickable chat buttons let an operator preview the current message, placement, and sound without changing the timer or deleting anything.

## Item Pond
A special storage where instead of permanently destroying cleared items, Clean Bill can collect them in a plugin style chest UI where they remain persistent.
- Open it with `/cb itempond`. Command works even if Item Pond is disabled.
- You can allow access for operators only or for everyone.
- While you can take items out, you can't put stuff in.
- Schedule an auto clear or manually do so. I call this feature Pond Wash.
- You can filter items to not be included on Pond Wash.

Only operators can use destructive Pond Wash controls by default.

## Mod commands

- `/cb or /cb` help — show the command guide
- `/cb status` — broadcast the current timer and Item Pond status
- `/cb clean` — start a cleanup immediately
- `/cb cancel` — restart the cleanup timer and clean later
- `/cb pause and /cb resume` — control the schedule
- `/cb config` — open the configuration menus
- `/cb itempond` — open the Item Pond

Command and clickable-button permissions are configurable where appropriate and possible. Status command is available to everyone. Configuration and administrative controls remain operator-protected.

## Unloaded chunk items

Clean Bill never force-loads chunks to try clear unloaded items. Instead, dropped items receive a persistent timestamp. If an eligible item misses a cleanup because its chunk was unloaded, it is caught when that chunk naturally loads again and the item gets cleared immediately without affecting performance.

Large cleanups are also spread across ticks, with no more than 200 item entities processed per tick. This avoids deleting a large backlog in one sudden burst which became an issue on my server when over five thousand items was cleared in one tick and crashed.

## What if server restarts?

Cleanup and Pond-wash timers are stored with the world and resume after a server restart. Item timestamps, Item Pond contents, and filtered storage are persistent as well. Offline time does not count down while the server is stopped.

# Logo reference
- Attack on titan, S1, EP15, Levi opening the window
<img src="https://static0.cbrimages.com/wordpress/wp-content/uploads/2020/10/cleaning.jpg?q=50&amp;fit=crop&amp;w=825&amp;dpr=1.5" alt="10 Best Things About Attack On Titan&#39;s Levi Ackerman"/>


