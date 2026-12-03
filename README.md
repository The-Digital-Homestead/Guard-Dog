<p align="center"><img src="digital_homestead_square_1024.png" alt="The Digital Homestead - Own Your Stack - by MISC" width="420"></p>

# The Homestead's Guard Dog
**Own Your Stack.** A free, plain-language list of the file types worth a sniff before you open them.

Most harm from a downloaded file happens in the first click. The big mail services already decided which file
types are too risky to deliver, but their lists are scattered and written for administrators. The Guard Dog puts
them in one file a person can read, with a note on what to do before opening each kind.

**It runs nothing.** It is a list, not a program. Read it yourself, or give it to your own AI and ask it to build a
checker for your computer (Windows, Mac or Linux). Nothing leaves your machine.

## What's here
| File | What it is |
|---|---|
| [`FILE_TYPES.yaml`](FILE_TYPES.yaml) | **The Guard Dog.** 12 groups of risky file types, from "runs the moment you open it" to "mostly data", what to do before opening each, name tricks like `invoice.pdf.exe`, and your own approved list. |
| [`PUPPY.yaml`](PUPPY.yaml) | **The Puppy.** The recipe that grows into a Guard Dog. Give it to your AI and say "Follow PUPPY.yaml and build me a Guard Dog": eight steps from the published sources to a tested list of your own, with a check at every step. |

## How to use it
1. Download `FILE_TYPES.yaml`.
2. **Best use - make it your AI agent's intake rule.** If an AI reads files for you, give it the list and tell it:
   *"Before you read any file that lands in my intake folder, check it against FILE_TYPES.yaml and stop if it is
   critical or high."*
3. Read the groups marked `critical` yourself. That is most of the value for a person.
4. Optional: ask your AI to *"Build me a checker from this list for my computer. Read every extension as text. Report
   what it finds; never delete or move anything."*
5. For high-stakes or recurring files only (your own automation scripts, the accounting installer), add them to
   `your_expected_list` with the maker's fingerprint. An empty list is fine.

**If you can run professional tools, use them too.** The `file` command, exiftool and your computer's own security
software know far more than any list. The Guard Dog is for the first look, by anyone, on any machine.

**A clean result means "nothing on this list was found", never "safe".**

**Every list has holes, ours included.** Well-built protection still gets gaps, and good teams find and patch them.
When you find a type this list misses, add it to your own copy, marked as your addition so it stays apart from
the published lists, and keep going.

## Where the list comes from
Every type in the `extensions` fields is on Microsoft Outlook's block list (133 types) or Gmail's (54 types). Types
we added ourselves sit in `added_by_misc`, so you can always tell their list from ours. The name tricks come from
the OWASP File Upload Cheat Sheet. Links to all three are at the top of the file.

## The rule this serves
**Transparency, not trust.** Every source is named, every addition is marked as ours, and the dog lets a file
through because you can show what it is, never because of what it says about itself.

## Why it's free
We fully trust you to build your own version of this. Everything you need is in the file and its sources.

## From MISC
MISC builds AI workflows that the people using them own: plain files, any app, their own hardware. We also offer
**The Digital Homestead Auditor** (free, [github.com/The-Digital-Homestead/Auditor](https://github.com/The-Digital-Homestead/Auditor))
and help building your own local stack, **The Digital Homestead Raising**.

**[Book a call with MISC](https://bookings.cloud.microsoft/bookwithme/user/7ff2f9ffa46d4c2695b8743bd8d55027@misc.construction?anonymous&ismsaljsauthenabled&ep=plink)**

## License
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): share it and adapt it, with credit to
**MISC, The Digital Homestead**. See [`LICENSE.md`](LICENSE.md).

## Version history
- **1.1 (2026-12-03):** the best use comes first: an AI agent's intake rule. A Windows way to see what a file really is, without opening it in Notepad. The approved list is now marked for high-stakes or recurring files only. Every list has holes, ours included: when you find one, add it to your copy as your own. A new rule for AI builders: print file names safely, because on Windows a checker can crash on the very file that hides a reversed name (found in our own small-model test setup). Why: an outside critique, weighed point by point.
- **1.0 (2026-12-03):** first public release. Before release, two separate AIs each built a checker from `FILE_TYPES.yaml` alone and ran it on 14 harmless stand-in files: both caught all 12 named like risky types and passed the 2 clean ones. Their notes on what was unclear were fixed before release.

---
The Homestead's Guard Dog by MISC · Own Your Stack · drafted with our local AI stack, reviewed by a person.
