# StoryGuard
A lightweight, F2P-friendly story continuity & prose guard built around zero-bloat Story Card configs. Designed to keep small-context models focused, consistent, and free of repetition without eating your active story history.

Everything is customized directly inside the auto-created "🛡️ StoryGuard Config" card (with a full guide in Notes)—no code editing required.

FEATURES:
• Card Gatekeeper (Saves Tokens): Strips stale Story Cards that haven't appeared in recent turns and caps max active cards per turn. Automatically protects Config, Calendar, Bond, Chronos, and InnerSelf Brain cards.
• Secret Vault (0 Tokens While Locked): Optional "🔐 Secret Vault" card hides [LOCKED] spoilers from the AI until revealed, preventing NPC omniscience leaks.
• Prose & Anti-Loop (0 Tokens When Clean):
  - Echo Snipper: Removes the AI's opening sentence if it repeats your last /do or /say action.
  - Anti-Cliché: Only injects a temporary ban when a crutch phrase repeats 2+ times in recent turns.
  - Loop Breaker: Detects stalled, repetitive beats and nudges the scene forward.
• Identity & Gender Lock + InnerSelf Scrubber: Anchors your character's pronouns (and any same-gender cast you specify) at the bottom of the prompt, and automatically fixes accidental pronoun drift inside InnerSelf "Brain" cards—while respecting your exception list.
• Beastman / Shifter Form Guard: Locks Kemono characters to smooth human skin with ears + tail only (no snout, muzzle, paws, or body fur), or keeps 2-form shifters strictly 100% Human or 100% Wolf.

COMMANDS:
• /pc male | female | nb | off
• /form auto | kemono | human | wolf | off
• /reveal Name | /lock Name

LOAD ORDER:
Place StoryGuard at the BOTTOM of your Scripts list (below InnerSelf and Time/Bond trackers) so its locks sit last in the prompt.
