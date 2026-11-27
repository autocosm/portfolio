# Inspiration Martial Arts prototype: image asset list

This list covers all 77 image slots in `inspiration-martial-arts-site.html` that stand in for photography. Each one has a stable **asset ID**.

## How to rotate in real images

1. Export each image as `<asset-id>.jpg` or `.webp`, using the sizes below.
2. In the prototype's `<script>`, find `const ASSET_SRC={};` and map IDs to files or data URIs:
   ```js
   const ASSET_SRC={
     "home-hero-1":"assets/home-hero-1.webp",
     "staff-greg-arcemont":"assets/staff-greg-arcemont.webp"
   };
   ```
   Any mapped ID renders as a cover-cropped `<img>` instead of the illustration. Anything you leave unmapped stays illustrated, so you can rotate images in one at a time.
3. To see the IDs on the page, open the **PROTOTYPE · tools** pill in the bottom-left corner and turn on **Show image asset IDs**. Each image slot then gets a yellow label.

If the prototype will run as a single file inside the case-study iframe, use data URIs, or host the images somewhere the iframe can load them.

## How sizes were measured

Sizes were measured in Chromium at 1440 px and 1920 px (desktop) and 390 px (phone).

- **Display max** is the largest the slot gets on screen, in CSS pixels.
- **Export at** is about 2x that size for retina screens, rounded to the stated aspect ratio.
- Every slot is cover-cropped from the center (`object-fit: cover`). Keep the main subject inside the **safe area** noted for each group.

## Shared art direction

Use these for every prompt so the set feels like one shoot:

- **Setting:** a bright, clean taekwondo dojang. Red, white and charcoal walls. Blue and red puzzle mats. A Korean flag and a US flag hang side by side on the wall. Large windows with daylight.
- **Uniforms:** white V-neck doboks. Belt colors follow the curriculum: white, orange, yellow, camo, green, purple, blue, brown, red, black. Instructors and masters wear black belts. The grand master's black belt has gold trim.
- **Cast:** a mix of ages, genders and skin tones, like the illustrations. Faces should read as happy, focused and encouraging, never aggressive.
- **Palette accents:** brand red `#d32f2f`, onyx `#13182b`, volt `#dee800`, indigo `#3b4cc0`, gold `#e6ba4b`. Small touches only, such as a volt water bottle or red mat edges.
- **Style:** natural documentary light, shallow depth of field, and a slight warm grade. No text or logos in the image except the storefront sign.
- **Minors:** many shots show children. AI-generated images avoid model releases. Real photos of students need parental releases.

---

## 1. Home page

### Hero columns
The home hero shows three tall image columns behind the headline and the trial form.

- **Export at:** 1200 × 1800 (2:3 portrait) each.
- **Display max:** 640 × 719 at 1920 px wide, and 480 × 719 at 1440 px wide. On phones each column shrinks to a strip about 130 × 1450.
- **Safe area:** keep subjects in the middle 40% horizontally. The bottom 40% sits under a dark gradient, and the left side of column 1 sits under the headline.

| ID | Scene and subjects |
|---|---|
| `home-hero-1` | A child (about 9–11, orange belt) mid front kick, leg high, toward the camera's right. Red-toned wall behind. Flags visible top left. |
| `home-hero-2` | Two students standing at attention side by side. A younger child (about 7, yellow belt) next to a teen or adult (about 16–30, black belt). Calm and proud. Indigo-toned wall. |
| `home-hero-3` | A teen or adult (about 14–25, green belt) throwing a straight punch in a front stance. Warm gold light from the windows. |

### "Sound familiar?" image rows
These are the two image-and-text rows that describe parents' concerns.

- **Export at:** 1500 × 1200 (5:4 landscape).
- **Display max:** 614 × 492.
- **Safe area:** center.

| ID | Scene and subjects |
|---|---|
| `home-pain-screens` | A single child (about 8–10, white belt) standing at attention on the mat. Bright, attentive and ready to learn. This answers the "always on screens" concern, so no devices appear. Cool slate and aqua tones. |
| `home-pain-confidence` | Two kids (about 8–11, green belt and orange belt) in fighting guard facing each other, smiling during a partner drill. Friendly, not combative. |

### Program cards
These cards appear on Home, Programs, and the "Other programs" section of each program page.

- **Export at:** 1200 × 900 (4:3).
- **Display max:** 424 × 318.
- **Safe area:** center. An age chip covers the top-left corner.

| ID | Scene and subjects |
|---|---|
| `program-card-little-dragons` | A Little Dragon (age 4–6, white belt) in ready stance, big smile. |
| `program-card-kids` | A child (age 7–12, yellow or orange belt) doing a roundhouse kick. |
| `program-card-teens` | A teen (age 13–17, green or blue belt) doing a jumping kick in the air. |
| `program-card-adults` | An adult (about 30–45, any color belt) throwing a punch, sweaty and focused. Reads as a "real workout". |

### Location cards
Location cards use the three storefront images listed under Locations (`location-*-exterior`).

### CTA band
See `cta-*` under Shared components.

---

## 2. Shared components

### Testimonial slider side image
This image shows on Home, location pages, program pages and About.

- **Export at:** 1200 × 900 (4:3).
- **Display max:** 488 × 342.
- **Not shown** under 992 px wide.
- **Safe area:** center.

| ID | Scene and subjects |
|---|---|
| `testimonial-aside` | A parent and child bowing to each other on the mat, smiling. Parent about 35–45 with a white belt (they train too). Child about 7 with a yellow belt. Slate-blue tones. |

### "Your first step starts now" CTA band
This is the image half of the 2-week-trial pitch near the bottom of most pages.

- **Export at:** 1920 × 1280 (3:2).
- **Display max:** 960 × 478 on desktop (half the width). About 390 × 256 on phones.
- **Safe area:** center. Top and bottom crop on wide screens.

All CTA images show the same idea: a student doing a flying side kick that breaks a wooden board held by an instructor. Three or four images can be shared across these IDs. Map several IDs to the same file if you like.

| ID | Scene and subjects |
|---|---|
| `cta-home` | A child (about 10, orange belt) doing a flying kick through a board. Red-toned backdrop. |
| `cta-locations` | Same action, indigo-toned backdrop. |
| `cta-programs` | Same action, gold-toned backdrop. |
| `cta-program-little-dragons` | A Little Dragon (age 5) doing a jumping front kick at a soft kicking shield held by a smiling instructor. Gold tones. |
| `cta-program-kids` | A child (about 9, yellow belt) breaking a board with a flying kick. Indigo tones. |
| `cta-program-teens` | A teen (about 15, blue belt) breaking a board with a flying kick. Red tones. |
| `cta-program-adults` | An adult (about 35, green belt) breaking a board with a jump kick. Dark onyx tones. |
| `cta-history` | A black belt (about 20) doing a flying kick. Warm gold, a "legacy" feel. |
| `cta-leadership` | An instructor (black belt) holding a board while a student kicks through it. Indigo tones. |
| `cta-curriculum` | A student (about 12, red belt) breaking a board at a belt test. Green tones. |
| `cta-first-class` | A beginner (about 8, white belt) breaking their first board, celebrating. Red tones. |

---

## 3. Locations

### Locations overview page

| ID | Scene and subjects | Export at | Display max | Safe area |
|---|---|---|---|---|
| `hero-locations` | Wide shot of a full class lined up and bowing in: four or more students of mixed ages (6 to adult) and belt colors, with an instructor facing them. | 2880 × 1200 (12:5) | 1920 × 478 desktop, 390 × 404 phone | Subjects between 45% and 75% horizontally. The left 50% sits under a dark gradient and the headline. |
| `locations-feature` | Three students of different ages (about 9, 16 and 40) side by side throwing a synchronized punch. Shows "one curriculum, every location". | 1400 × 1400 (1:1) | 622 × 622 | Center |

### Storefront exteriors
Each exterior appears twice: as the location card image (16:9) and as the full-width hero background on that location's page.

- **Export at:** 2880 × 1620 (16:9).
- **Display max:** 1920 × 538 (hero). Location cards are 424 × 238. On phones the hero is a tall crop, about 390 × 840.
- **Safe area:** keep the door and sign centered. The hero's left half sits under a dark gradient.

| ID | Scene and subjects |
|---|---|
| `location-kennesaw-exterior` | Daytime shopping-center storefront for Inspiration Martial Arts Kennesaw at 3895 Cherokee St. A red sign with the white wordmark. Window decals showing kicking silhouettes. Parking out front. A parent and child walking in. |
| `location-johns-creek-exterior` | Johns Creek storefront at 6000 Medlock Bridge Pkwy, in a suburban retail strip. Same signage. Late-afternoon light. |
| `location-free-home-exterior` | Free Home storefront at 12420 Cumming Hwy, Canton. The newest school, so a fresh, clean facade. Optionally a "Now open" banner. |

### Location gallery: "Life at {location}"
There are six photos per location, 18 in all. Each opens full-size in a lightbox.

- **Export at:** 1800 × 1200 (3:2) for every tile.
- **Grid sizes:**
  - Tile 1 is the large tile: 652 × 364.
  - Tiles 2–5: 320 × 176.
  - Tile 6 is a wide strip: 652 × 176.
- **Lightbox:** up to 1024 px wide.
- **Safe area:** center. Tile 6 crops to a thin horizontal band, so keep its subjects in the middle third vertically.

| Tile | IDs (replace `{loc}` with `kennesaw`, `johns-creek` or `free-home`) | Scene and subjects |
|---|---|---|
| 1 | `gallery-{loc}-1` | **Board breaking.** A student (about 11, green belt) mid-kick through a board held by an instructor. Classmates cheer in the background. |
| 2 | `gallery-{loc}-2` | **Bow-in.** Students in a line bowing at the start of class, with flags on the wall. |
| 3 | `gallery-{loc}-3` | **Forms practice.** A teen (yellow or green belt) performing a poomsae movement. |
| 4 | `gallery-{loc}-4` | **Flying kicks.** A child airborne over the mat. |
| 5 | `gallery-{loc}-5` | **Partner drills.** Two students practicing blocks with a target paddle. |
| 6 | `gallery-{loc}-6` | **Belt ceremony.** Three students facing the camera, each receiving a new belt from an instructor. |

Vary the people and the room across the three locations so each gallery feels like its own school.

---

## 4. Staff portraits
Portraits are shown in a circle, framed by a ring in the person's belt color.

- **Export at:** 800 × 800 (1:1).
- **Display max:** 224 × 224 for the Leadership page features, 160 × 160 elsewhere.
- **Safe area:** face centered. Crop at mid-chest, leaving headroom.
- **Style:** a light, warm studio backdrop in gold, blue or blush. Each person wears a white dobok with their black belt visible at the bottom edge.

| ID | Person | Description |
|---|---|---|
| `staff-greg-arcemont` | Grand Master Greg Arcemont, Chief of Instruction, 9th degree | Senior man, 60s, bald with a gray beard. Warm, wise smile. Black belt with gold trim. Gold backdrop. |
| `staff-jonathan-chapovsky` | Master Jonathan Chapovsky, Owner, 6th degree | Man, about 40s, short hair, confident and friendly. |
| `staff-josh-chapovsky` | Josh Chapovsky, Regional Developer, 4th degree | Man, about 30s, curly hair, energetic grin. |
| `staff-emily-crabtree` | Emily Crabtree, Regional Program Director, 3rd degree | Woman, about 30s, long hair, approachable. |
| `staff-chad-hill` | Senior Master Chad Hill, Kennesaw School Manager, 5th degree | Man, about 30s–40s, short hair, steady and kind. |
| `staff-harper-zinicola` | Harper Zinicola, Kennesaw Chief Instructor, 2nd degree | Young woman, about 20s, ponytail, high energy. Teaches kids. |
| `staff-magnus-ashley` | Magnus Ashley, Johns Creek Chief Instructor, 2nd degree | Young man, about 20s, short hair. Sparring coach. |
| `staff-michael-crowe` | Michael Crowe, Kennesaw Instructor, 1st degree | Adult man who came back to train as an adult. Use your own photo here if you prefer. |

The names, ranks and roles come from the Webflow CMS. Match the real people's appearance if you use real photos.

---

## 5. Programs

### Programs overview hero

| ID | Scene and subjects | Export at | Display max | Safe area |
|---|---|---|---|---|
| `hero-programs` | Four students of four ages in a row, each doing a different technique: a Little Dragon (5) standing at attention, a kid (9) kicking, a teen (15) jumping, an adult (35) punching. | 2880 × 1200 (12:5) | 1920 × 478 desktop, 390 × 374 phone | Subjects between 45% and 80% horizontally. The left half sits under the headline. |

### Program pages
Each program page has three images. The hero is a single student on the right, with room for text on the left. The feature image shows two students. The CTA image is listed in section 2.

- **Hero:** export at 2880 × 1200 (12:5). Display max 1920 × 568 on desktop and 390 × 590 on phone. Put the subject at about 65–75% across. On phones the crop is centered, so keep the subject's body within the middle 40% if possible, or accept a partial crop.
- **Feature:** export at 1400 × 1400 (1:1). Display max 622 × 622.

| ID | Scene and subjects |
|---|---|
| `hero-program-little-dragons` | One Little Dragon (age 4–6, white or orange belt) in ready stance, beaming, with flags behind. Gold tones. |
| `program-little-dragons-feature` | Two Little Dragons, one in guard and one at attention, with an instructor kneeling at their level giving a high five. |
| `hero-program-kids` | One child (age 7–12, yellow belt) doing a high roundhouse kick. Indigo tones. |
| `program-kids-feature` | Two kids, one in guard and one kicking a pad, with a coach encouraging them. |
| `hero-program-teens` | One teen (age 13–17, green or blue belt) doing a flying jump kick. Red tones. Athletic. |
| `program-teens-feature` | Two teens sparring lightly in protective gear, with a black belt supervising. |
| `hero-program-adults` | One adult (about 30–50, any belt) throwing a strong punch on a heavy bag or in the air. Dark onyx tones. A real workout. |
| `program-adults-feature` | Two adults, one holding a pad and one punching. A parent-age student next to a younger black belt. |

---

## 6. About section

| ID | Scene and subjects | Export at | Display max | Safe area |
|---|---|---|---|---|
| `hero-about` | A whole class of five or more, mixed ages, all bowing in unison. Warm gold accents. | 2880 × 1200 (12:5) | 1920 × 508, phone 390 × 471 | Subjects at 45–85% across |
| `about-card-history` | Archival-feeling shot: a young black belt doing a side kick in an older, simpler dojang. Optional film grain. | 1280 × 720 (16:9) | 424 × 239 | Center |
| `about-card-leadership` | An instructor bowing to the class. | 1280 × 720 (16:9) | 424 × 239 | Center |
| `about-card-curriculum` | A student punching with a row of colored belts hanging on the wall behind. | 1280 × 720 (16:9) | 424 × 239 | Center |
| `hero-history` | A single black belt with a gold-trimmed belt (the grand master) standing at attention in soft, warm, nostalgic light. | 2880 × 1200 (12:5) | 1920 × 449, phone 390 × 404 | Subject at 55–75% across |
| `hero-leadership` | Three instructors standing together: the grand master with a gold-trimmed belt in the center, two masters beside him. Arms folded, smiling. | 2880 × 1200 (12:5) | 1920 × 478, phone 390 × 374 | Group at 45–80% across |
| `hero-curriculum` | Four students in a row punching. Their belts go from orange to green to blue to black, showing progression. | 2880 × 1200 (12:5) | 1920 × 478, phone 390 × 374 | Group at 40–85% across |

---

## 7. Reviews, first class, and trial

| ID | Scene and subjects | Export at | Display max | Safe area |
|---|---|---|---|---|
| `hero-reviews` | A family moment after class: a parent hugging a child (about 7, yellow belt) as another student bows nearby. Warm and candid. | 2880 × 1200 (12:5) | 1920 × 419, phone 390 × 404 | Subjects at 50–80% across |
| `hero-first-class` | A brand-new student (about 7, a fresh white belt, slightly nervous smile) bowing to a kind instructor on day one. | 2880 × 1200 (12:5) | 1920 × 538, phone 390 × 463 | Subjects at 50–80% across |
| `hero-trial` | An instructor welcoming a new adult student (about 30, white belt) with a bow. An open, friendly front-desk feel. | 2880 × 1200 (12:5) | 1920 × 478, phone 390 × 374 | Subjects at 50–80% across |

### "Short videos from our team" thumbnails (First class page)
These are poster frames for the Ayers lead-nurture videos. The same image is reused as the backdrop of the video player.

- **Export at:** 1920 × 1200 (16:10).
- **Display max:** 424 × 265 for the card, and up to 896 × 504 (16:9) in the player.
- **Safe area:** center. Leave the middle clear for the play button.

| ID | Video | Scene and subjects |
|---|---|---|
| `video-expect` | What to expect at your first class | An instructor speaking to the camera at the dojang entrance, standing relaxed. Red tones. |
| `video-parent` | How to be a black belt parent | A parent bowing with their child, or a parent cheering from the viewing area. Indigo tones. |
| `video-eight` | The first 8 weeks: why it matters | A student (about 12) punching mid-drill, determined. Gold tones. |
| `video-adult` | Why I came back to train as an adult | An adult (about 40) kicking, with a big grin. Onyx tones. |
| `video-week5` | Why week 5 is where the magic happens | A child jumping mid-kick, a breakthrough moment. Red tones. |
| `video-reluctant` | What to say when your kid doesn't want to come | A child (about 8) standing at attention, a little unsure, with a parent's encouraging hand on their shoulder. Slate tones. |

The final videos are vertical (9:16) for text and email. These assets are only the website thumbnails.

---

## Not on this list

- **Maps** on each location page are illustrative. In production, replace them with a Google Maps embed or a static map. That's not an image asset.
- **Review avatars** are initials on colored circles by design, so there's no photo to replace.
- **Logo and icons** are already vector brand assets.

## Quick count

| Group | Assets |
|---|---|
| Page heroes | 13 |
| Home hero columns | 3 |
| Storefront exteriors | 3 |
| CTA band | 11 (can share 3–4 images) |
| Program cards | 4 |
| Feature and "Sound familiar?" images | 7 |
| About cards | 3 |
| Testimonial side image | 1 |
| Location galleries | 18 |
| Video thumbnails | 6 |
| Staff portraits | 8 |
| **Total** | **77 asset IDs** (storefront images each appear in two places) |
