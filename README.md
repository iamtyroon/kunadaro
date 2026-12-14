# KunaDaro?

*Jua kuna nini bila kuscroll.*

**Project brief · v0.2 · December 2026**  
**Status:** Design only. No live account is connected, and no monitoring is running.

KunaDaro? is a planned WhatsApp bot that cuts through the clutter in Kenyan class group chats. It gives students a short, private digest of what matters so they don't have to scroll through stickers, sales posts and side conversations. It is designed for existing groups, including archived ones, without needing chat exports, phone notifications, or a browser running day to day.

## What the user does

1. Links their WhatsApp account to the bot.
2. Sees the groups the connector can list and selects which groups to monitor. They can pause or change the selection.
3. Gets at most one private WhatsApp digest per hour, and only if there is a new or materially revised school update.

**Example (fictional)**

> **Records Management · Assessment update**  
> The class rep says CAT 2 is tomorrow at 11 a.m. EAT. Venue not yet confirmed.  
> Source: class group, 3:42 p.m. EAT.

The bot does not post to groups, delete or hide messages inside WhatsApp, or change group settings. It filters its own digest.

## How it works

| Layer | Responsibility |
|---|---|
| **Cloud connector** | Link once, discover groups, and stream new messages from selected groups. A browserless connector is a proof-of-concept candidate. Live ingestion and private WhatsApp delivery must both be verified; neither is implemented yet. |
| **Multilingual + multimodal AI** | Read English, Kiswahili, Sheng and mixed messages. Use quoted or nearby messages to interpret replies and jokes. Read relevant screenshots and posters with OCR or a vision model. Extract the unit, update, effective time, required action and source evidence. |
| **Decision layer** | Surface CATs, assignments, deadlines, cancellations, venues and meaningful corrections. Omit clear ads, buy/sell posts, campaigns and standalone banter. Keep academic facts embedded in jokes. Distinguish a question from a confirmed announcement; use designated class reps for attribution. |
| **Hourly digest** | Combine new and corrected updates, deduplicate reposts, and show where each item came from. Send nothing in a quiet hour. Store delivery state so a retry does not resend a digest unnecessarily. |

Start with Gemma 4 E4B-IT as the candidate chat and image reader and Laya as the decision layer. Benchmark them before fine-tuning; neither is deployed. Evaluate redacted, labeled conversation windows across groups before fine-tuning. Include mixed-language replies, timetable screenshots, an ad disguised as a school notice, a student leader forwarding an academic notice, and a correction inside a joke thread. Keep raw exports, identifying examples and account details out of this repository.

## Milestones

1. **Live connection:** List groups, select one archived test group, and receive a new message while the user's laptop is off. Verify an unselected group does not enter processing.
2. **Private delivery:** Confirm the bot can send a digest privately in WhatsApp. Verify a quiet hour sends nothing, repeated events don't produce duplicate updates, and a correction sends only the revised result.
3. **Model evaluation:** Replay redacted or synthetic examples. Measure missed important updates, false alerts, and incorrect deadlines or source attribution before expanding coverage.

## Living decisions

- **v0.1:** Live messages are the source; exports are for evaluation only. Default delivery is an hourly, change-only private WhatsApp digest. Group moderation actions are out of scope.
- **v0.2:** KunaDaro? is the project name. The product promise is less scrolling in busy student groups, without modifying the original chats.
- **To validate:** The connector for archived groups, the private WhatsApp delivery path, and the best text and vision models for multilingual school chat.

Update this README as decisions change. Record changes here rather than treating this first brief as a fixed spec.
