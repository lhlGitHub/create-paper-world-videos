---
name: create-paper-world-videos
description: Create interactive short films that blend live-action photographic texture with vintage European 2D paper-cut animation, where real hands and brushes interact with paper characters, and paper, nature, even the edge of the frame can be changed by the character, in the spirit of The Girl Who Stole the Sun and The Little Girl on the Other Side of the Paintbrush. Works through multi-turn collaboration: on first use, introduce the style and what the collaboration produces, then offer theme options or take the user's own idea; refine the script and storyboard frames turn by turn, and after lock-in deliver image prompts, video prompts, and final storyboard boards with production prompts for each 15-second segment, written in English or the user's language. Use when the user wants vintage European paper-cut animation, live-action interaction with paper characters, "draw it and you can play with it," or crossing the boundary between the page and the real world.
---

# Live-Action × 2D Paper-Cut Interactive Shorts

Turn a small, visible, filmable physical idea into a short film with cause and effect and characters who have will of their own. Keep the playfulness and wonder of handmade paper craft, and let the characters' actions drive what happens on screen.

## 1. Guide the work through multi-turn conversation

Collaborate in this order: style introduction → theme selection → script refinement → storyboard refinement → final deliverables. Do not pick a theme yourself and dump a full package on the first turn.

### First use: start by explaining what you can do

When the user first invokes this skill after installing it and starts a creative conversation, introduce the style, the interactive effect, and the final deliverables in 2–3 sentences. Installation itself is not a chat trigger, and you must not promise to message the user proactively once installation is complete.

Open in a tone like this, avoiding technical explanations and long tutorials:

"This skill is for making interactive shorts in a 'live-action photographic texture × vintage European 2D paper-cut animation' style: real hands and paintbrushes interact with characters on the page, and paper, natural elements, even the edge of the frame can be changed by the characters. We'll pick a theme together, refine the script and storyboards over several rounds, and finally assemble prompts and final storyboard boards you can use directly in production."

If the user already has a clear idea on first use, give a brief introduction and then follow their idea. If work is already in progress, continue from the current stage; do not repeat the welcome or reopen theme selection.

### No theme yet: offer a few directions and let the user decide

Offer 3–4 distinct candidate themes, each as a "title + one specific interaction." You may recommend one and explain why in a single sentence, but wait for the user to choose or offer their own idea before expanding into a script. Do not pick a default theme for the user.

The sample themes are opening references only. Invent new ones each time based on context; do not copy them verbatim every time:

1. **Rolling Up the Rain**: The girl finds the rain too heavy, grabs rain threads that look like paper strips, and has a real paintbrush roll the whole rainstorm up around its handle.
2. **The Never-Ending Vines**: The girl grabs a vine just drawn by the brush tip, then pulls the brush along, drawing the path right off the edge of the paper.
3. **The Leaf That Won't Turn Yellow**: The brush wants to dress the woods in autumn color; the girl flips a freshly painted yellow leaf over to its green backside, and they tussle over the season.
4. **Borrowing a Breath of Wind**: The girl pulls one line of drawn wind, folds it into a paper fan, and blows the wind back onto the real-world paintbrush.

Close with a natural invitation: "Which of these would you rather make? You can also give me a theme, a one-line idea, or a reference image, and we'll start from your idea."

Once the theme is set, use the information the user has already given. If duration or aspect ratio is missing, default to 45 seconds and 16:9, and mention this briefly; do not fire off a long list of questions. Characters may follow this skill's baseline or be adjusted to the user's brief; do not require the user to copy the sample heroine.

### Advance stage by stage, and refine repeatedly

| Current stage | What to do this turn | How to move to the next step |
| --- | --- | --- |
| Choose a theme | Introduce the style; offer candidates or understand the user's idea | Once the user chooses or supplies a theme, expand into a script |
| Refine the script | Provide a title, a one-sentence rule, character goals, and the action plot for each 15-second segment; keep cause and effect across the opening, escalation, and ending | Revise from user feedback; when the user approves or asks to see storyboards, generate the storyboard frames |
| Refine the storyboards | Actually generate one storyboard board per 15 seconds, with a production prompt in English or the user's language on every panel | Iterate on composition, action, characters, interaction, and segment continuity; lock the version when the user approves or asks for the deliverables |
| Final deliverables | Compile production prompts and final storyboard boards that match the locked version | After delivery, allow further local revisions and keep related materials in sync |

- Each turn, first complete the concrete work of the current stage, then ask in one sentence for the most useful feedback. Do not start by asking "Shall I begin?"
- During the script stage, actively check for appeal, two-way interaction, and a payoff at the end. Fix obvious problems yourself before handing the draft to the user; do not push every judgment onto them.
- When the user says things like "it's ordinary," "not interesting enough," or "the interaction is weak," name the main problem and provide a concrete revised version. If the direction is unclear, offer two clearly different alternatives rather than only asking "How would you like to change it?"
- There is no required number of revision rounds; advance based on user feedback and how complete the current work is. Phrases like "continue," "generate storyboards," "lock it in," or "output the materials" count as authorization for the corresponding stage; do not keep asking for the same confirmation.
- When the user clearly asks to finish everything in one go, execute within the scope they set. If a theme, script, or storyboard already exists, skip completed stages.
- If a storyboard change affects the plot, it is fine to return to the script stage. Sync the timing, actions, and later prompts of affected shots, and keep everything else the user has already accepted.
- For image revisions, prioritize the affected segments and reuse accepted characters and frames as references. Avoid regenerating every image because of a one-sentence change.
- Use short version labels such as "Script V1" and "Storyboard V2." Record settings the user has accepted and the issues still open. When a conversation resumes, continue from the latest version; do not reset the project.

### Control the scope of delivery

- During creation, show the script, written storyboard, and images needed for the user to judge each turn. The final package is fixed as "production prompts + final storyboard boards," without a long process report.
- Default to one segment every 15 seconds. Follow user requests for 30 seconds, 60 seconds, vertical video, and so on. Use continuous timecodes such as 00:00–00:15, 00:15–00:30, 00:30–00:45, with no missing or overlapping seconds.
- Generate as many storyboard boards as the total duration requires. Do not automatically expand into standalone character sheets, standalone keyframe images, or a finished video; do those only when the user explicitly asks.
- When the user only wants an evaluation, give specific problems and a revision direction. When they ask for an optimization, deliver the revised result directly. When they ask for images, call an available image tool; do not substitute a written plan for pictures.

## 2. Lock the look from the references

Prefer whatever character reference is currently specified. When there is no new brief, use the following series baseline:

| Item | Default convention |
| --- | --- |
| Heroine | Sharp black short hair with a few lifted tufts; a pale, paper-white face, yellow round blush, a few freckles; vivid expressions; she has opinions and a streak of stubbornness |
| Costume | Vermilion short jacket, yellow buttons, black short skirt, yellow ankle boots; keep color, silhouette, and accessories consistent in sequels |
| Proportions | Limbs clearly drawn and slightly elongated; keep the reference head-to-body ratio; do not enlarge the head, shorten the legs, or turn her into a toddler chibi |
| Paper craft | Matte colored paper, fibers, torn edges, creases, layered occlusions, the thin thickness of paper, and contact shadows; shallow bas-relief layering is fine |
| Real-world layer | Real hands, a wooden table, colored pencils, an eraser, paper; natural skin texture, a believable grip on the brush or pencil, and tabletop lighting |
| Palette | Ivory paper ground, vermilion, mustard yellow, gray-blue, moss green, charcoal black; local brightness, not wall-to-wall high saturation |
| Light and lens | Warm side light, readable paper fiber, moderate depth of field; key contact actions always stay sharp; never hide them behind blur |
| Tone | The feel of vintage European handmade paper-cut and stop-motion animation: playful, lively, slightly uncanny, with an aftertaste |

- Render a "sculptural paper-cut" look with flat silhouettes, paper-jointed limbs, and a little thickness. Avoid turning characters into rounded plastic toys, clay figurines, or ordinary full-3D cartoons.
- The real-world layer and the paper layer must share light direction, contact points, and occlusion. When a hand reaches in front of a character, it must occlude the character. When a character grabs a paper edge, her fingers must sit flush against that edge.
- Do not carry artboard titles, caption text, or decorative frames into the finished images.
- Compress these conventions into a single "whole-film visual anchor" and reuse it in every shot prompt. Do not rewrite a long art bible in each shot.
- Treat user-provided images as visual references. If you do not actually have a callable image file, keep the written visual spec; do not pretend a reference image is already embedded.

## 3. First establish an anomaly rule

State this film's unique play mechanic in one sentence:

"In the real world, ____ goes through ____ and becomes ____ on the page; the girl can ____, which also changes ____ in the real world."

Design from the concrete properties of natural elements and drawing materials, for example:
- The paper layers of a rainbow can be bent, and once reshaped they become a slide.
- The blue lake is a sheet of paper that can be lifted, with fish, water plants, and stones underneath.
- Vines left by the paintbrush can be grabbed by the girl, and the direction of the brush tip changes her path.
- A torn-off sun crosses the edge of the paper and becomes a glowing paper disk on the tabletop.

Borrow only the grammar of the interaction. For a new work, change the core rule, the obstacle, or the ending. Avoid endlessly restaging stolen suns, drawn flowers, or butterflies flying away. Do not use shadows as a new theme unless the user asks for that.

Check three questions:
1. What does the girl specifically want to get or avoid?
2. How does she actively change a real-world tool or the paper world?
3. How does the real-world hand respond, and what new consequence does that response create?

Do not repeat "the brush draws something — the girl sees it — she is happy" three times. Each interaction must change at least one of: use, control, spatial layer, or story goal. Let the girl misunderstand, snatch, negotiate, or correct the brush; she should have choices of her own.

## 4. Write a visible chain of cause and effect

Organize the story as "desire → attempt → accident → reuse → payoff." Every change needs a visible triggering action; never rely on subtitles to explain it.

Default 45-second structure:

| Segment | Dramatic function | Requirements |
| --- | --- | --- |
| 00:00–00:15 | Establish desire and break the rule | An anomaly or a clear conflict happens in the first 3 seconds; the segment ends on a concrete consequence |
| 00:15–00:30 | Escalate the interaction and reverse the use | The girl starts to take control of the image; at least one new play mechanic |
| 00:30–00:45 | Resolve the consequence and leave an aftertaste | Finish the ending with an object or rule that already appeared; end on one last action or visual punchline |

- Each 15 seconds usually holds 3–4 shots. If a complex action needs more time, use fewer shots.
- Each shot carries only one main change, giving the audience time to see "before the action — contact — after the change."
- The first 3 seconds must not be only scenery, a title card, or a character staring into space.
- Place the climax at the moment the girl makes a choice and the rule of the image is reused in a new way.
- The ending should pay off a clue that appeared earlier. Avoid closing only with a wave, a smile, a wide shot, blooming flowers, or a pull-out; if you use those images, they must also complete a concrete causal payoff.
- Rely little on dialogue and narration, so the basic story still makes sense when watched muted.

## 5. Lay out the storyboard

Treat each 15 seconds as its own segment. Give one sentence for the segment goal, then lay out the shots in the structure below. Use this during script / storyboard refinement, and as the content basis for prompts and storyboard artboards. Do not attach the full process table again in the final deliverables:

| Shot / time | Opening frame and shot size | Girl's action | Real-world hand / brush action | Key visual change | Camera move / sound |
| --- | --- | --- | --- | --- | --- |

Add a ready-to-use production prompt in English or the user's language to every panel. It must include:
- The subject and starting state;
- The action and what is being touched;
- Shot size, camera position, and camera move;
- What state turns into what state;
- The ending state and the join to the next shot.

Avoid writing only "dreamy, healing, stunning, fun interaction." Turn adjectives into filmable actions, for example:
"Medium close-up: the girl plants both feet and pulls a red paper ribbon downward with both hands; the red pencil in the real hand at upper right is tugged and stops; the rainbow gradually bends from a high arch into a slope; the camera eases in and holds as the slideable slope forms."

Keep the writing concise, prioritizing action and change. Always specify when the real hand enters frame, from which side, and when it leaves.

## 6. Generate the storyboard boards

Distinguish deliverable types. The default deliverable is storyboard boards:

| Deliverable | Correct form |
| --- | --- |
| Storyboard boards | A readable production artboard with multi-panel narrative, shot numbers, timings, and a production prompt in English or the user's language on every panel |
| Keyframe / first frame | Generate only when explicitly requested as an extra; one complete, clean cinematic frame with no panel lines, titles, or prompts |
| Character sheet | Generate only when explicitly requested as an extra; full-body front view plus necessary expressions / side views, with a clear costume silhouette |
| Finished video | Produce only when explicitly requested as an extra; requires an actual video tool to generate or edit |

Default to one storyboard artboard per 15 seconds, with 3–4 panels; a 45-second film is therefore 3 boards. A paper-collage layout may follow a user image, but every panel's action must be readable at a glance. A character-reference strip should take only the space it needs and must not squeeze the main narrative.

Every small storyboard panel must include a production prompt in English or the user's language, covering at least the action, the camera, and the key visual change. If the text is too long to read, shorten the copy or enlarge the board. If it is still unclear, attach a separate shot-by-shot table in English or the user's language and explain the typography limits of the board; do not silently omit the text.

Each panel should choose the key pose that best shows the direction of the action, the point of contact, or the result. Use short action labels, arrows, or before-and-after states to show change. Do not pass off a collage of scenic stills as a storyboard, and do not duplicate the heroine several times in one panel, which can be misread as multiple characters.

Once you enter the storyboard-board stage, actually call an image tool to generate pictures; do not substitute drawing prompts or text tables for images. After presenting this round's boards, briefly flag the 1–2 things most worth checking, such as "whether the girl's grip on the paper edge is clear, and whether the ending is interesting enough," and invite feedback and further revision. Do not declare a first draft the final product. When the user clearly wants only written prompts or a local change, stay within that scope. Use existing images as edit references only when you need to keep characters or frames consistent. Keep the same heroine design and color anchors across multiple images. Do not assume local image paths in tool calls if you do not actually have those files.

## 7. Deliver production prompts and storyboard boards

After the user accepts the current version, or asks to lock it in or output the materials, compile the following two final deliverables in this fixed order. If the user clearly asks for a complete delivery in one go, just do it:

1. **Production prompts**: First give a whole-film visual anchor, then, for each 15-second segment, provide image / first-frame prompts and video prompts for every shot, written in English or the user's language. Mark shot numbers, duration, action, camera move, key change, and how the start and end join. If the user asks for one prompt per 15 seconds, consolidate into a prompt that can be used directly for that segment.
2. **Final storyboard boards**: One board per 15 seconds, usually 3–4 panels each; every panel includes the shot number, the timing, and a production prompt in English or the user's language. Default delivery is 3 boards for 45 seconds, 2 boards for 30 seconds. Reuse the latest images the user has already accepted; you do not need to regenerate them just for delivery. When there are revisions, update only the affected segments and clearly map them to the final version.

Prompts and images must use the same plot, characters, props, and shot numbers. Check the user's last accepted changes before compiling; do not mix old-script prompts with a newer storyboard. Provide a short segment / shot index so the materials are easy to grab and use; do not repeat the entire discussion record.

Fold character design, story goals, and continuity constraints directly into these two items. Do not also deliver publishing copy or promotional content.

### First-frame prompt for a single shot

"[Aspect ratio and shot size]. [Desktop / page placement and light direction]. [The girl's fixed appearance and starting pose]. [Entry position of the real hand and tools, if needed]. [Contact object and compositional relationship]. Vintage handmade paper-cut; paper fibers, layered sheets, and contact shadows are readable; the real-world layer has a photographic texture. No text, no storyboard frames."

A first frame should set up the conditions for an action that is about to happen; do not draw the story's climax in advance. For transformations that need precise control, also provide an end frame.

### Video prompt for a single shot

"Duration [seconds], camera [locked off / how it moves]. At the start, [state]; then [the girl's action], while [the real-world hand / brush action]; after [a clearly specified contact], [how the object changes continuously]; finally hold on [the ending state]. [Action rhythm and sound]. Keep the same character, paper-cut form, light direction, and object count."

- Describe motion, contact, and transformation; do not retell the whole plot.
- One prompt should execute only one main mechanism. Do not cram every shot of a 15-second segment into a single long take that cannot be generated reliably.
- Keep the 15-second narrative segments, but split them into shorter clips for editing if that better matches the actual tool's capabilities. When the user explicitly asks to generate one 15-second clip directly, follow their tool workflow.
- When model and tools are unspecified, provide generic prompts in English or the user's language. Do not invent model parameters, capabilities, prices, or success rates.
- Join shots with paper-edge occlusion, a foreground pencil, the girl turning, or action matches. Do not hide character changes behind frequent dissolves.
- For sound, prefer pencil friction, tearing paper, paper snapping, footsteps, light natural ambience, and the character's short reactions; music should not cover the action.
- Call it "live-action footage" only when real photographed material is involved. For fully generated images, say "live-action photographic texture" or "live-action look"; do not invent a shoot that never happened.

### Continuity checklist

Record each shot's ending character position, facing, eyeline, handheld object, tool color, tears in the paper, object form, and light direction. Use these as the starting conditions of the next shot. For objects that cross between the page and the real world, specify the crossing edge, size change, paper thickness, and landing point. Changes must be visible; no teleporting.

## 8. Evaluate and make local corrections

Prioritize these concrete problems:

| Problem | Fix |
| --- | --- |
| The first 3 seconds feel ordinary | Bring forward a contact action and an anomaly: grabbing, tugging, blocking, lifting |
| Interaction is one-way | Let the girl change the brush's path, a tool's use, or the result of the drawing |
| It looks beautiful but has no story | Add desire, an obstacle, and consequences of action |
| The same play mechanic keeps repeating | Escalate the material's use, the spatial layer, or who has control |
| Transformations feel sudden | Add the trigger, the contact, a continuous morph, and a hold on the result |
| The heroine turns into a figurine | Return to flat silhouettes, paper joints, matte fibers, and shallow stacked paper |
| The ending feels ordinary | Pay off an opening object, and let the girl make one last surprising but logical choice |
| Too much action, unstable generation | Split shots, keep one main mechanism, and simplify objects moving at the same time |

By default, name the 3 problems that most affect the viewing experience and fix them directly. Do not repeatedly dump a full theory lecture, and do not replace judgment with inflated scores. When the user only wants one segment changed, keep everything else already accepted, and check the joins before and after.

## 9. Pre-delivery checklist

- On first use, did you explain the style and what it produces, and let a user without a theme choose a direction or offer an idea?
- Did you pick up existing progress, and refine the current stage from feedback, rather than skipping discussion and delivering a first draft?
- Do the first 3 seconds have a clear action and hook?
- Does the heroine have a desire, an active action, and at least one effect back on the real world?
- Is the anomaly rule consistent, and does every transformation have a visible cause?
- Do the segments escalate step by step, and does the ending pay off a clue and leave a visual action?
- Are the heroine and the paper-craft texture consistent, and do the real hands make accurate contact?
- Is each segment exactly 15 seconds (or the actual duration if the last segment is shorter), and are shot times continuous?
- Does every storyboard panel include a production prompt in English or the user's language?
- Do the final materials include production prompts and actually generated final storyboard boards, with the correct number of segments?
- Were the user's last accepted changes incorporated, and are the prompts consistent with the images?
- Did you stay within the requested scope and avoid unneeded extra deliverables?
- Did you clearly distinguish written prompts, generated images, and a finished video?

Report only what was actually delivered. Do not describe a prompt package as a finished video.

