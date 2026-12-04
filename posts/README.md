# Posts

One folder per post: `YYYY-MM-DD-short-name/`. Each folder keeps everything needed to remake or edit the post later.

```
2026-12-02-resume-workshop/
├── post.html                      ← the design (edit text here)
├── assets/                        ← photo + partner logo used in it
├── resume-workshop-1080x1350.png  ← the file you upload to Instagram
└── caption.txt                    ← the caption
```

## How to make a new post

1. **Collect the facts:**
   - Event name (≤14 characters per line).
   - Date and time.
   - Room.
   - What people should do.
   - Any perk.
   - For a collab: the partner's logo file.
2. **Pick the reference.** Today the approved layout is P1 Statement:
   - **Interest Meeting variant:** gold photo band, wordmark, partner row. Use it for announcements.
   - **Photo cover variant:** full-colour photo. Use it for thank-yous and recaps.
   - **Light, no photo:** for smaller or bonus events, like the Dec 2 resume workshop. Collab header, upright type, perk line in red.
3. **Copy the last similar post folder** (e.g. this one) and rename it.
4. **Edit `post.html`:**
   - Change the headline, the two detail lines and the italic line.
   - Swap `assets/photo.jpg` and the partner logo.
   - Keep everything else.
5. **Render and check:** from `vertex-brand-guidelines/`, run:

   ```
   python3 scripts/render_check.py ../posts/<folder>/post.html --out ../posts/<folder>/qa
   ```

   Fix anything it flags. Then **look at** `qa/01.png` and `qa/01-thumb.png`, checking for:
   - text over busy parts of the photo;
   - collisions;
   - odd line breaks.
6. **Export:** copy `qa/01.png` to `<name>-1080x1350.png`.
7. **Post:**
   - On Instagram, use **Tag people → Invite collaborator** for collabs, so it appears on both accounts.
   - Tap the crop icon so it posts at full 4:5.

Or ask Claude (with the `vertex-brand-guidelines` skill installed): *"Make a post for [event] using the Interest Meeting layout, partner [name], here's their logo."*

## Collab rules
- **Who goes first:** when we host, the header reads **Vertex Fund × [Partner]**, with our mark and name first and theirs second at the same height, like the Dec 2 post. When they host, ask whether they want to design it.
- **Partner logo:** use their real logo file in its own colours, on a paper (`#FAFAF8`) tile if it has a white background or dark parts. Never recolour it, and never lock it up with our mark.
- **Their brand colours** stay inside their logo only.
