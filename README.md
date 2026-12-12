# COLOuis Selling Copy Lite

A free prompt that helps small sellers identify why a buyer might hesitate, then turn a product fact into one selling point and one draft.

## What it looks like

Sample product (a fictional canvas tote), run through the COLOuis method — full edition shown; the free prompt gives a shorter single draft.

**Before**
> Fold-flat canvas market tote. Two inside pockets keep keys and a phone separate from groceries. Long cotton handles fit over a shoulder. The bag folds into its own pocket for storage.

**Where buyers hesitate:** keys and phone sink to the bottom of the bag, and you end up digging past the groceries at the checkout.
**The one reason to buy:** two inside pockets give keys and phone their own place, away from the groceries.

**After**
> **Canvas market tote: keys and phone get their own pockets**
> Two inside pockets hold your keys and phone where you can reach them, so you're not digging past the milk at checkout.


## Use it

1. Copy the full text of [free_en.md](free_en.md) into the AI chat you already use.
2. Give it your product, intended buyer, price, sales platform, verifiable product facts, and writing language.
3. Check the draft against what you actually sell before publishing it.

[简体中文](README.zh-Hans.md) · [Claude plugin source](skills/pain-point-selling-copy-lite/)

## Install as a skill

- Claude Code: `/plugin marketplace add louisen0o0/colouis-selling-copy-free`, then `/plugin install pain-point-selling-copy-lite@colouis`
- Other agents (Codex, Cursor, Gemini CLI…): `npx skills add louisen0o0/colouis-selling-copy-free`

## Use it in Gemini
Download the skill package ([colouis-selling-copy-free.zip](https://drive.google.com/file/d/1RVYBZV8AWN7xdMf341RycWfsFFhiJfnk/view)), open gemini.google.com → Settings → Skills → Create → Upload, pick the zip, then type `@colouis-selling-copy-free` in a chat and give it your product details. Needs a personal Google account (18+).

**Self-promotion notice:** every result this skill writes ends with one line promoting our paid full edition (COLOuis Selling Copy Skill, https://salaco.dev/selling-copy). It contains no affiliate or tracking links. You can delete that line before using the copy.

## Use it in ChatGPT
Open chatgpt.com, create a Project, and paste the whole [free prompt](free_en.md) into the project's Instructions. Then start chats in that project and give it your product details. Or simply paste the prompt at the start of any chat.

## Use it in Claude
Download the skill package ([colouis-selling-copy-free.zip](https://drive.google.com/file/d/1RVYBZV8AWN7xdMf341RycWfsFFhiJfnk/view)), open claude.ai → Settings → Capabilities → Skills, and upload the zip. Then give it your product details in any chat. Claude Code users: see "Install as a skill" above.

## Free and full editions

- Free: one draft at a time, with imagination fixed at level 2.
- Full: three ranked drafts, adjustable imagination levels 1–5, 18 languages and 10 platforms (incl. Etsy and Amazon). Business-to-business writing and large-scale production are available in higher editions.

[Full edition](https://salaco.dev/selling-copy)

## License

See [LICENSE](LICENSE) for CC BY-NC 4.0. COLOuis also permits you to run the unmodified free prompt internally to produce copy for your own business. This additional permission does not authorize reselling the prompt itself.

COLOuis

---
If this helped you sell, a ⭐ on this repo helps other small sellers find it.
