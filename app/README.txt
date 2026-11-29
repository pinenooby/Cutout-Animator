Cutout Animator - Prototype 13 (P-9, web version)

Open index.html in a modern browser (Chrome, Edge or Firefox). No install or internet needed.

STUDIO             Rig and cut in any order.
                   1. Skeleton: load a skeleton (four-legged, bird, fish, snake) or draw your own.
                      Every bone starts exactly where you press: on either end of a bone, anywhere along a bone, or in empty space.
                      Blue joint bones turn at their start. Green fixed bones are rigid.
                   2. Picture: open any picture. Pick a bone, then paint the part with Keep +
                      or Smart Keep and press Finish cut. Polish with Magic Pen (scribble over a part: it cuts the
                      similar colour), Pen or Lasso.
                   3. Back on Skeleton: drag, resize, turn, flip or duplicate each part to place it.
                   Save, then press Animate on the Saved Characters page. "Edit rig" reopens it.
                   Bones with no picture are invisible joints.
SAVED CHARACTERS   Animate, edit, rename, copy, export, import or delete characters.
ANIMATION STUDIO   Pose the pieces, build frames, press Play. Changes save automatically.
                   "+ Add character" puts another saved character in the scene.
TWEENING           Pose two frames, then "Tween to next" or "Tween all frames".
FRAME AND VIDEO    Pick a frame size, then "Export MP4" (Chrome or Edge recommended).
                   "Upload video" shows a video behind your characters as a guide.

Saved characters live in this browser on this computer. Use Export for backups.
Ready-made motions need pieces named: head, body, left arm, right arm, left leg, right leg.
Older characters made with the old Cut/Assemble steps still open through "Edit pieces".

P-8 CHANGES (cutout made simple)
- Skeleton: "Person" is now the first ready-made rig (head, arms, hands, legs, feet). Just press Load skeleton.
- Picture: pick a bone in "Cut parts for this bone", click a region. The piece goes onto that bone by itself.
  Cut a second piece for the same bone (closed hand): it becomes Form 2 of that bone, centred on the first one.
  In Skeleton > Pictures, "This picture is..." changes which form a picture belongs to.
- Animation Studio: pick the piece, then "Form" switches it (Normal / Form 2...). Each frame remembers its form.

LATEST
- Skeleton: "+ Add bone at end of selected" adds a connected bone in one click. Dragging a new bone now snaps to the end of the nearest (or selected) bone.
- Picture: new "Cut parts" list. Every cut shows there with a bone dropdown (attaches the part), a form dropdown and Delete.
  "Cut parts for this bone" can be set to (none) so you cut first and attach later from the list.

ZOOM AND PENS
- Zoom: mouse wheel, two-finger pinch, the Zoom buttons (+ / - / Fit) or the Hand tool (drag to move the view). Works in Picture and in Skeleton.
- Keep + : the green area is the part you keep (positive). Only what you paint is marked.
- Erase - : removes green (negative). Only what you paint is changed. Right-click = undo.
- Polish : drag along an edge. It snaps the edge to the colour boundary, trims fringes and fills small gaps.
- Then press Finish cut. "Undo pen" steps back, "Clear" drops the green area.

P-9 CHANGES
- You can cut a picture without making a skeleton first. Pieces wait in the Cut parts list until you pick a bone.
- Picture: everything starts NEGATIVE (not kept). Paint with Keep + and it turns
  POSITIVE (green). Erase - sends it back to negative. Finish cut turns the green area into a part, then it is all negative again.
- Keep + is the first tool and is a plain round brush. Paint to make things positive. Erase - is a plain round eraser.
- Switching tools no longer throws away the green area.

- Smart Keep and Smart Erase tools. They paint and erase like Keep + and Erase -, only under the pen. They work on the
  picture's own pixels: the colour under the CENTRE of the pen decides what is kept or erased (only that colour, never
  across an edge), and the blurry edge pixels and dark outline next to it come along. "Colour match" sets how strict they are.
- Regions are gone from the screen: no Regions tool, no Regions panel, no coloured overlay. You only see your picture
  (green where you have kept something). Nothing is split into regions any more.

P-9 SMART PEN UPDATE
- Smart Keep / Smart Erase now work pixel by pixel. The pen follows the colour under its centre when you start the stroke,
  spreads only through touching pixels inside the circle, and stops exactly on the edge. Blurry edge pixels are measured:
  more than half the pen colour goes with it, otherwise it stays with the neighbour. No fringe, no guessed outline.
  Keep the centre of the pen on the colour you want. Do a dark outline as its own stroke.
- The automatic colour regions (region overlay, Auto cut, region picking) are removed.
- Hold the right mouse button and drag to move the picture. A quick right-click (no drag) still undoes.
- Skeleton: bones can start anywhere (either end of a bone, the middle of a bone, or free space). New button "Add bone at start of selected" grows the other end. Move joints can now move the start of free-standing bones too.
- Icons added to the cutting tools, skeleton tools and main buttons, plus a browser-tab icon.
- Skeleton: Copy bone / Paste bone (Ctrl+C, Ctrl+V). Copy takes the selected bone and everything hanging off it. "Paste at end of selected" attaches the copy to the tip of the selected bone.
- Skeleton: the selected bone shows its Length (px) and Rotation (degrees; 0 = pointing right, clockwise is positive) in the panel and on the canvas. Type a number or use the sliders to set them. Changing length slides the tip and carries the bones on it; changing rotation turns the bone and everything hanging off it. Buttons: -15, +15 and Snap 15.
- Picture: new Finish pen tool. Click a green (kept) area and the whole connected green area becomes a part at once. Green areas that do not touch it are left alone and stay green. A click that just misses green picks the nearest green.
- Parts as cards: every cut part shows in the side panel as a card with its picture, a label you can rename, where it is attached, and Delete. This is on both the Picture and Skeleton screens.
- Attach by clicking: on Skeleton, select a bone on the map, then click a part card. The part goes onto that bone, sized to it, and the Adjust image tool turns on.
- Adjust image tool (was Move pictures): click a part or its card. Drag the image to move it, the square corners to resize, the round knob to turn (Shift snaps to 15 degrees). "Fit to bone" resets its size and place on the bone. "Turn to bone" lines its long side up with the bone.

P-10 CHANGES
- Skeleton: new "Select part" tool (first one). Click the long part of a bone, not its end points, to select it.
- Skeleton: two copy buttons. "Copy a segment" takes only the selected bone. "Copy segment and children" also takes everything hanging off it.
- Cut parts are no longer placed on the map. They wait as cards in the panel. Select a bone, then click a card: the part appears on that bone, fitted and turned along it.
- Adjust image: side squares stretch a part one way, corner squares resize it. New Stretch slider. Stretch is kept when you save and in the animation.

P-11 CHANGES
- Picture: your Rigture drawing (head, body, arms, legs, hands, feet) opens by itself every time the Picture: cut parts screen has no picture. Open picture... still loads your own, and "Start over" brings the template back.

P-12 CHANGES
- Skeleton screen: the Parts panel now sits straight under the Skeleton panel. Bones, joints and accessories are all called constraints.
- Parts: pick a constraint, click a card to put the part on it. Click the same card with another constraint selected and it puts a copy there (the original stays). Use Flip for the other side.
- New constraint type: Accessory (purple). It turns on its own like a joint. Click its + (Select part tool), or use "Add image to this accessory...", to add a picture to it.
- Transformations: each constraint can have up to four looks (default names Default, Left look, Right look, Form 4). Rename them in the Transformations panel. In Parts, "This picture is the transformation..." says which look a picture belongs to.
- Loadouts: a loadout picks a transformation for every constraint. Make and edit them in the Loadouts panel (Default, Left look and Right look are made for you). In the Animation Studio, choose a loadout and press "Apply to this frame" or "Apply to all frames" to switch the whole character at once. Loadouts are saved with the character.

P-13 CHANGES
- Accessory is now a point stuck to a segment, not a bone. It can sit anywhere around the segment (eyes, mouth, a hat...) and moves and turns with it. It has no length.
- Place one: pick Accessory under the bone types, then click on the map (it sticks to the selected or nearest segment), or press "Add accessory on selected segment".
- Drag the purple diamond (Select part or Move joints tool) to put it anywhere. Its picture and all its transformations move with it. A dashed line shows which segment it belongs to.
- Click an empty accessory to add its picture. Dragging its picture in Adjust image moves the whole accessory too.
- In the Animation Studio an accessory is its own piece, so it can be turned and moved on its own and can use transformations (for example eye looking left or right).

P-20 CHANGES (Animation Studio)
- Zoom the frame to edit small details: mouse wheel, two-finger pinch, the + / - / Fit buttons on the stage, or the Hand button (drag to move the view; middle mouse button also moves it).
  This only changes what you see while editing. The export and the Frame size / Character size sliders are not affected.
- New "Layers and look" panel: 
  Layers: every piece is listed front first. Click a name to pick it, use the arrows (or To back / Back 1 / Forward 1 / To front) to change its layer.
  Show / hide: the tick next to each piece. Hiding a piece does not hide the pieces attached to it.
  Opacity: slider for the selected piece (0 to 100 percent).
  Transformation: the look of the selected piece (Default, Left look...). Use the Loadout box in "Pose the pieces" to switch the whole character.
  "Apply to every frame" makes the change in all frames; otherwise it changes only the current frame. Opacity is tweened between frames; layer, show/hide and transformation switch at the halfway point.
- Layers, visibility, opacity and transformations are saved with the animation, exported and used in MP4.

P-20 CHANGES (Animation Studio)
- New Stretch tool (next to Move piece). Drag a piece to make it longer or shorter along its bone. The picture stretches with it, and the pieces attached
  further along are carried out or pulled in. A "Stretch" slider in Layers and look does the same by number. Stretch is per frame, is tweened between frames,
  can be applied to every frame, is cleared by Reset piece, and is saved, exported and used in MP4. Characters saved before P-20 guess the bone direction
  from the picture and the pieces attached to it. Press Save again in the Skeleton screen to store the exact bone direction.
- Ragdoll now has a Weight slider. Light is snappy and settles quickly. Heavy follows your pointer slowly and keeps swinging and drifting longer.
  The middle (50) is the old behaviour.

P-20 CHANGES (Animation Studio)
- Return limbs (Characters panel): select a character (click one of its pieces or its name), press Return limbs and every limb of that character goes back
  to its default place in this frame (angle, slide and stretch are cleared). "Return limbs (all frames)" does it in every frame. The body keeps its place. Undo brings it back.
- Ragdoll no longer snaps: limbs you moved by hand (Move piece) or stretched stay where they are when ragdoll starts, and the grab now follows your mouse smoothly.
- Weight now means how much the ragdoll resists the mouse. Light follows closely. Heavy lags behind your pointer and is hard to pull. 50 is the normal setting.

P-20 CHANGES
- Ragdoll Weight is much stronger. The slider now covers a far bigger range, and a heavy ragdoll has a speed limit: at 100 it crawls after your pointer
  however fast you pull, at 75 it is clearly sluggish, 50 is normal, near 0 it follows instantly.

P-20 CHANGES
- Animation Studio: left-click and drag on empty space now moves the view (the map) in every tool, so it never moves the scene by accident.
  The scene only moves with right-drag, or with the Move all tool when you press on a piece. Wheel and pinch still zoom.

P-20 CHANGES (two studios)
- There are now two rig studios at the top: "Simple Rig Studio" and "Complex Rig Studio". They never share their work, so editing a
  stickman no longer clashes with a complex rig.
  Simple Rig Studio  = the stickman way: 1. Cut pieces from a picture, 2. Assemble (set the red joint dot and what each piece is attached to), Save.
  Complex Rig Studio = skeleton, parts, constraints, accessories, transformations and loadouts.
- Saved Characters: a stickman-style character shows "Edit in Simple Studio". A complex one shows "Edit in Complex Studio".
  The old "Edit pieces" button on complex characters (which turned off rig editing) is gone. The "3. Rig" button in the Simple Studio is gone too.
- Complex Rig Studio > Skeleton list: new first choice "Rigture drawing (ready-made complex rig, pictures attached)". Press Load skeleton and your
  drawing is a complex rig: Person skeleton (body, spine, head, shoulders, arms, hands, hips, legs, feet) with the 10 drawn parts on their bones.
  Press Save character. Rigture-complex.cutchar.json is the same character ready to import on the Saved Characters page.

P-20 CHANGES
- Saved Characters: "Rigture (complex rig)" is added by itself the first time you open this version (once; if you delete it, it stays deleted).
  Edit in Complex Studio opens it. Rigture-complex.cutchar.json is still there for importing elsewhere.
- Animation Studio: new "Background image..." (and "Remove image") under Frame size. The picture fills the frame (cropped to fit), shows on the stage and
  in the MP4, and is saved with the animation.
- Animation Studio: hold the RIGHT mouse button and drag to move the scene box (the frame) over the scene. The panel still sets its size, zoom and position by number.
  The Move all tool still moves the characters themselves. Left-drag on empty space still moves the view.
- Simple Rig Studio: new Transformations and Loadouts panels.
  Transformations: select a piece, choose "another look of: ..." for it and pick which look (2 to 4). Put it where it should sit; its joint dot is lined up with the
  other piece's. Name each look in the boxes. Loadouts: pick a look for every piece at once (Default, Left look and Right look are made for you).
  In the Animation Studio the same Loadout box and Form list work for simple characters. Saved and exported with the character.

P-21 CHANGES
Simple Rig Studio (Assemble step)
- New Weld tool. Drag a piece onto the piece it hangs from and let go: it joins there and that piece becomes its parent
  (grab it by its red dot to keep the joint, or anywhere else to make that spot the new joint). Or click the piece, then click the
  other piece where they meet. Pieces hanging from it (a hand on an arm) come along. Esc cancels.
- "Weld selected to its parent" and "Weld all pieces" put every red joint dot onto its parent (the stickman arms were floating next to the body).
  Green ring = connected, orange ring = gap, dashed line = parent. Saving offers to weld loose pieces first.
- Ragdoll keeps joints tighter: more solver passes, and joints get the last word each step.
- New Rotate piece tool (drag around the red dot, Shift snaps to 15 degrees) and a Turn slider / number box / -15 / +15 / Snap / Reset.
  The picture is re-made from the original each time, so it never blurs. Saved with the character.
- New Reference panel: Stickman or your own picture, faint behind the pieces. Not saved with the character.
Animation Studio
- New Save animation (Ctrl+S) and Open animation... under the frames: a .json file with every frame, speed, scene, characters, background and reference.
  It also saves in this browser as before.
- New Reference panel: Stickman (drawn the size of your character) or your own picture, with a Strength slider. A guide only: never exported.
- Frame bar: + Copy, + Blank and Delete buttons next to the play controls, and small + / x buttons on the selected frame in the strip.

P-22 CHANGES (Animation Studio)
- New tools Fix limb and Unfix limb (in the tool list, next to Ragdoll). Fix limb: click a limb and that spot is pinned to the ground.
  In Ragdoll the limb stays on its pin and can only swing round it, and the rest of the character hangs from it, like a pin or a chain.
  A blue cross marks each pin. Unfix limb: click a fixed limb to free it. "Unfix all limbs" frees everything. Pins are saved with the animation.
- New button "Save limb lengths into character" (Characters panel). Make limbs shorter or longer with the Stretch tool in the current frame,
  press it, and those lengths become the character's normal size and are saved into Saved Characters (the card shows it too).
  All your frames keep looking the same. For a complex rig (like Rigture) the Complex Studio still has the old bone lengths.

RIGHT-CLICK CIRCLE MENU (Animation Studio)
- Right-click a piece (no drag) and a ring of circles appears at that spot. The orange top circle is Pin. Press it and the limb is pinned exactly where you right-clicked.
- In Ragdoll, a pinned limb cannot move away from its pin but can still turn round it, like a paper pinned to a board. The rest of the character hangs from it.
- Right-click a pinned limb and the same circle says Unpin.
- The other circles switch tool: Rotate, Move, Ragdoll, IK drag, Stretch. Click outside or press Esc to close the menu.
- Right-click on empty space shows the circles with Pin greyed out. Right-DRAG still moves the scene box, as before.

TWEENING FIX (Flow)
- New easing "Flow (keeps moving through frames)" is now the default. The old "Ease in and out" slowed every gap to a stop at both ends, so the figure stopped on each frame. Flow also looks at the frame before and the frame after, so the speed arriving at a frame is the speed leaving it. It only slows where the motion truly turns round, and it never overshoots a frame. Angles still take the short way round.
- It is used by Smooth playback, Tween to next, Tween all frames and Export MP4. The old easings are still in the list.
- Smooth playback is now ON by default for a new session, so frames glide into each other. Turn it off to see plain frames. Saved animations keep the easing and Smooth playback setting they were saved with.

ICON AND MOUSE RING
- The app icon (window, installer, browser tab, and the little logo at the left of the tabs) is now your drawing.
- A ring is drawn around the mouse pointer so you can always see where it is: black with a white edge, so it shows on light and dark. It shrinks and turns orange while a button is held. The "Mouse ring" button at the right end of the tab bar turns it on or off, and remembers the choice.
- Animations saved before this update are switched to Flow and Smooth playback when you open them (they used "Ease in and out" with no smooth playback, which is what made them stop on every frame). A deliberately chosen easing such as Overshoot or Bounce is kept. From now on a saved animation keeps exactly the settings you chose.

NEW (export, right-click, undo)
- Export: Quality (Draft / Standard / High / Maximum / Custom Mbps), Video size (frame size up to 4K) and smooth frame rate (24/30/60). The note under them shows the estimated file size.
- Right-click circle menu now also has Delete (a limb is hidden in every frame; on empty space it deletes the frame), Undo and Redo.
- Ctrl+Z undo, Ctrl+Y or Ctrl+Shift+Z redo, in the Animation Studio (pins included) and the Complex Rig Studio (Undo/Redo buttons for bones and parts).
- Complex Rig Studio: "Delete whole skeleton" button (removes all bones, pictures stay), and the Delete key removes the selected bone (and what hangs off it) or the selected part. Undo brings it back.
- Animation Studio: every character in the Characters list has a Delete button (the first one is hidden in all frames, added ones are removed). "Restore limbs" brings back deleted/hidden limbs of the selected character in every frame. Undo also works.
- Undo all: buttons in the Animation Studio, Complex Rig Studio and the cutting panel (with Redo pen; 30 pen steps; Ctrl+Z / Ctrl+Y work there too). Redo brings everything back.

FINAL P3: long help text in the panels is now tucked behind a small "Info" button. Click it to open the explanation, click again to close it.

FINAL P4: mouse buttons swapped on the maps.
- Animation Studio: hold the RIGHT button and drag to move the map (the whole view). Left-drag on empty space now moves the scene box (what right-drag used to do). A plain right-click on a piece still opens the circle menu.
- Skeleton: hold the RIGHT button and drag to move the map. Picture screen: right-hold already moved the picture, left never does.

FINAL P5: Skeleton screen has a new "Delete whole character" button (under "Delete whole skeleton"). It removes every bone and every picture in one go. Undo (Ctrl+Z or the Undo button) brings them back.
Delete whole skeleton still removes only the bones and keeps the pictures. A character you already saved is not deleted until you save again.

FINAL P6: Animation Studio has a new tool "Delete character" (last in the tools list, also in the right-click circle menu on a piece).
Click any limb and the whole character it belongs to is deleted with all its limbs, after a confirmation. The tool switches back to Rotate afterwards so you cannot delete twice by accident.
A character you added to the scene is removed from it. The first character is hidden in every frame, and Undo or "Restore limbs" brings it back.

FINAL P7: fixed "Delete character" doing nothing in some windows. The confirmation is now a panel inside the page (Delete / Cancel, Esc cancels), because the browser's own confirm box can be blocked. The Skeleton "Delete whole character" button uses it too.

FINAL P8: a deleted or hidden limb no longer leaves its joint dot (or its fixed-limb cross) on the stage.

P-22.3 CHANGES (Animation Studio)
- Left-drag on empty space no longer moves the scene. Place the scene with the Frame size panel instead:
  Left and right, Up and down, and the new Angle (turns the characters in the frame, -180 to 180 degrees; type a number
  or use the slider). Reset view puts all three back. The Angle is saved with the animation and used in the MP4.
  (The "Move all" tool, and right-drag to move the view, are unchanged.)
- Background image can be moved: once an image is loaded, Background left and right, up and down and size appear under it.
  Tick "Drag on the stage to move the background" to move it by dragging on empty space (off by default).
  Saved with the animation and used in the MP4.
- Export MP4 now opens an Export window first: Quality (or custom bitrate), Video size, Smooth frame rate, Repeat,
  and Adjust the picture (Brightness, Contrast, Colour strength). These settings moved here from the Video panel.

P-22.4 CHANGES (Picture: Finish pen)
- Finish pen no longer makes the part straight away. Click a green area and it is OUTLINED (orange line). Click more green areas, even
  ones far away, to add them to the same outline; click an outlined area again to take it out.
- A green check mark appears at the top right of the picture. Press it (or Enter) to make ONE part from everything outlined.
  The cross next to it (or Esc) drops the outline. Green that is not outlined stays green for later.
- "Finish cut" does the same as the check mark while Finish pen is the tool. Painting, Undo or switching tool drops a pending outline.

SOUND (Animation Studio)
- New Sound bar under the frame strip. Press "+ Add sound..." and pick one or more files (mp3, wav, ogg, m4a, aac, flac, opus). The sound is placed at the
  current frame's time. Each sound is saved inside the animation (so Save animation, Export and Copy carry it too). Limits: 15 MB per file, about 40 MB in total.
- The Sound timeline shows seconds on top, the start of every frame (orange ticks, numbers when zoomed in) and a dashed line where the animation ends.
  Every sound is a bar with its waveform. Drag it to move it (it snaps to frame starts and to other sounds). Drag its left or right edge to trim it.
  Click the numbers on top to jump to that time. - / + / Fit zoom the timeline (Ctrl + mouse wheel works too).
- Click a sound to change its name, start time (in seconds), Volume (0 to 200 percent) or Mute it, to Preview it alone, or Delete it (the Delete key works while the timeline is selected).
- Press Play and the sounds play along with the frames, starting again with each loop. "Play sound" turns all sound off while you work.
- Export MP4 has a new "Include sound" tick. All sounds are mixed and put in the MP4 as AAC (or Opus if this browser cannot make AAC). If Repeat is more than 1,
  the sounds repeat with each pass. Sound that runs past the end of the animation is cut at the end. If this browser cannot encode sound, the video is made without it and the note says so.

SOUND BAR: NOW ABOVE THE FRAMES, WITH HILLS, PITCH, CUT AND RECORD
- The Sound bar now sits at the very top of the Animation Studio, above the canvas.
- Every sound is drawn as hills of volume: a mirrored row of thin dotted bars, as tall as the sound is loud at that moment. Quiet parts are flat, loud
  parts are tall hills, so you can see where each word or beat lands and match the mouth shapes to it. Pieces of the same file share a colour.
- Record: press "● Record", talk, press "■ Stop recording". The recording is added at the current frame's time. The small meter shows your level (it turns
  red if you are too loud). Tick "Play while recording" to run the animation while you speak (use headphones so the speakers are not picked up).
  The first time, your computer asks to allow the microphone.
- Knife line and Cut: the red line with the blade handle on the Sound timeline is the knife line. Drag its handle (or click and drag on the numbers on top) to put it
  exactly where you want to cut, even between frames; its time is shown next to it. While the animation plays, the knife line moves along with the sound.
  Pick a sound and press "✂ Cut at knife" (or press S while the timeline is selected, even during playback) and the sound becomes two pieces that you can move,
  trim or delete on their own. The pieces share the same file, so cutting does not make the animation file bigger. Sounds that do not overlap share a row.
- Pitch: pick a sound, then type a number in Pitch or drag its slider. The number is in semitones: +12 is one octave higher, -12 one octave lower, 0 is normal.
  The pitch is also written on the sound's bar (for example "+5 st"). The 0 button puts it back to normal.
  * "Keep speed" OFF: it works like a record player. Higher is also faster, so the sound gets shorter (and lower is slower and longer).
  * "Keep speed" ON: the pitch changes but the length and timing stay the same, so your lip sync does not move. It takes a moment to process (the bar says
    "Shifting pitch..."), and the result is best for small and medium changes. Very large changes (more than about 8 semitones) sound a bit rough.
- Pitch, cuts and recordings are all kept when you save the animation, and they are in the exported MP4.

P-22.7 CHANGES (Animation Studio, left panel)
- A grid of buttons at the top of the left panel: Characters, Frame size, Tools, Layers, Video, Reference, Frames, Tweening, Speed, Motions.
  Press one to show only that section, so you no longer scroll through everything. "All" shows every section one under the other, as before.
  "Tools" is the Pose the pieces section. The grid stays at the top while you scroll, and the program remembers the last section you used.

P-22.8 CHANGES (Animation Studio: LIGHTING, rendered in the MP4)
- New "Lighting" button in the grid at the top of the left panel. Tick "Lighting on" to switch it on. Pick a Look (Dark room, Headlamp, Emergency lights, Neon,
  Spotlight, Moonlight) or build your own.
- AMBIENT LIGHT: the scene is only as bright as its ambient light (colour + brightness). Lights add to it, the same way a 2D game engine's light map works.
- LIGHTS (up to 8). Each light has a SHAPE (Point soft, Point with small bright core, Ring glow, Rays, Spotlight cone, Half circle, Tube light, Disc),
  colour, brightness, range, direction, cone angle (for the spotlight), flicker (changes from frame to frame), and "Casts shadows".
- SHADOW-CASTING LIGHTS: every piece blocks the light and throws a shadow behind it onto the background and onto other pieces. Shadow softness is global.
  Untick "Casts shadows" on a light to make it shine straight through (a light that casts no shadows).
- FOLLOWS: a light can follow a piece (for example a headlamp on the head). It moves and turns with that piece in every frame. The Headlamp look does this.
  Left and right / Up and down then move the light along the piece.
- Drag a light's dot on the stage to move it (it never moves the scene). Edge shading puts a highlight on the edge of each piece that faces a light and a soft shade
  on the opposite edge. Glow adds a soft bloom around each light.
- Export MP4 has "Render the lighting". Lighting is saved with the animation. "Show lighting while editing" turns the preview off if the stage feels slow.

P-22.9 CHANGES (Lighting: a lighting type for every piece)
- In the Lighting section, "Piece lighting": pick a piece, then pick its type. The types are relative to each piece, so every piece can be different.
  * Back: lit by the lights and casts a shadow (the default).
  * Light influence: lit by the lights, casts no shadow.
  * Blocking (middle): a dark silhouette with a rim of light on the edge that faces the light. Casts a shadow.
  * Front: a dark silhouette with a rim of light. Casts no shadow.
  Back and Light influence sit under the light layer (the lights colour and darken them). Blocking and Front sit over it, so they stay dark.
  "Set every piece to this type" changes all pieces at once. Types are saved with the animation and used in the MP4.

PAINT SECTION (Animation Studio, left panel)
- Paint is now its own section in the left panel: press the "Paint" button in the section grid (next to Layers). The two paint tools are no longer in the Tools list.
- Pick "Paint on object" (drag on a piece: the paint goes only where that piece is) or "Paint on background" (paints on the scene behind the characters).
- Choose what to paint with: click "Color" and pick a colour, or click one of the pictures under "Uploaded Textures".
- "Upload texture" adds one or more pictures (PNG or JPG) to the Uploaded Textures box. They stay in the app for next time. Press the x on a texture to remove it.
- Texture size, Brush size and Erase paint are in the same section. The Clear buttons remove the paint of one object, of all objects, or of the background.
- Press "Stop painting", or pick any tool in the Tools section, to go back to posing. Paint is saved with the scene and appears in the exported video.


LIGHTING AND PAINT PER FRAME
- Lighting and Paint now belong to each frame. Change them on one frame and the other frames keep their own. Pick a frame, then light or paint it.
- New and copied frames start with the look of the frame before them.
- "Change every frame at once" (Lighting and Paint panels) applies a change to all frames.
- Playing and Export MP4 show each frame's own lighting and paint. With smooth playback the lights glide between frames; paint changes on the frame.
- Undo and Redo include lighting and paint.

OPEN ANIMATION
- "Open animation..." now asks: "Load an animation file..." or "New blank animation" (one empty frame, same characters, frame size and background colour, no lighting, paint or sounds).

ADDING / DELETING CHARACTERS
- The frame is built around the first character only, so adding or deleting other characters never moves or resizes any character. A new character appears beside the others; use the Move tool, or lower "Character size", to place it.

COPY AND PASTE A LIMB
- Right-click menu: Copy and Paste (also Ctrl+C / Ctrl+V on the selected limb). Copy takes the limb's exact turn, place, look, size, see-through, layer and hidden state in this frame. Right-click a limb (any frame, any character) and Paste to give it exactly that. Paste on empty space puts it back on the copied limb. Undo works.

CHARACTERS COME AND GO PER FRAME
- A character you add on frame 5 appears from frame 5 on (it is hidden in frames 1-4). Add on frame 1 and it is in every frame.
- Characters panel: "Enter here" shows the character from the current frame on (and hides it before). "Exit here" hides it from the current frame on. Undo works.

SIMPLE RIG: SET JOINT AND OUTLINES
- Set joint now picks the piece under the mouse: click any piece and it is selected and its red joint dot goes exactly where you click.
  (Clicking just outside the selected piece still sets its joint, for joints on the edge. Clicking far away does nothing.) Right-click does the same.
- Outlines in the Assemble step: the selected piece has an orange outline that follows its shape. With Set joint, a blue outline shows the piece you are about to pick.

WELD NO LONGER MOVES PIECES (Simple Rig)
- The Weld tool keeps every piece exactly where it is. Press on a piece where it should hinge (that spot becomes its red dot; press right on the existing dot to keep it),
  drag to the piece it hangs from and let go. A dashed line shows where it is going. Only the joint and the parent change. Or click the piece, then click the other piece.
- "Weld selected to its parent" and "Weld all pieces" now move only the red joint dot, onto the spot where the piece meets its parent. The pieces themselves never move.
- Saving still offers to weld loose pieces first, and it only moves joint dots too.

P-22.13 CHANGES (Paint: Upload texture)
- Upload texture now tries up to three different ways to read the picture, so one reader failing does not stop it. A texture is also kept safely if
  the browser cannot make a smaller copy or a temporary picture address.
- If a file still cannot be opened, the message now says WHY (for example: the file is empty because it is a cloud file that is not downloaded yet,
  it is really a HEIC photo with a .jpg name, or it is not a picture) and stays on screen for 10 seconds.

P-22.14 CHANGES (Paint: Transparency)
- A third way to paint, next to Color and Upload texture: TRANSPARENCY. Pick Paint on object, press Transparency, then drag on a piece: the part you paint
  is no longer drawn, so you see through it to whatever is behind. Use it for a prop being eaten (a bite, bit by bit over several frames) or for invisibility.
- Tick "Erase paint" while Transparency is chosen to bring the painted-away part back. "Clear this object's paint" clears the colour and the transparency.
- Transparency belongs to the frame you are on, like all paint: new frames start like the one before, Undo/Redo and Save work, and it shows in the MP4.
- Lighting understands it: a piece that has been painted away stops casting a shadow and stops blocking light where it is gone, and its rim light follows the new edge.
- On the background, Transparency simply rubs the background paint out.

P-37 CHANGES (Material)
- A material now has a real surface pattern, so it shows on a flat-coloured object: Brick, Concrete, Wood planks, Tiles, Rough stone, Metal, Plastic, Velvet, Glass.
  A material has no colour of its own. It changes how light or dark the object looks (its value) and how it answers the light (bumps catch the light). The paint colour stays.
- Picking a material in the list now switches on "Paint material on object" by itself. Click an object to put the material on it. Press Stop when you are done.
- With no light on it, a material is shown lit softly from the top left, so you can always see it is on the object. With Lighting on, the bumps answer your real lights.
- New sliders: Value (darker to lighter) and Pattern size. They are used when you paint or fill. "Set value and size on the selected object" changes an object that already has a material, without repainting.
- Materials saved with an older version still open, with the normal value and pattern size.

LIGHTS ARE ANIMATED FRAME BY FRAME, LIKE CHARACTERS
- A light is like a character: when you press "+ Add light" it is added to EVERY frame, and "Delete light" removes it from every frame. "Lighting on" and the Look presets also apply to every frame.
- Each frame keeps its own position, brightness, range, direction, colour and on/off for every light, and its own ambient light, like a pose. Go to a frame and move the light, change its
  brightness or turn it off there: only that frame changes. That is how you animate a light.
- What a light IS stays the same in every frame: its shape, what it is welded to, whether it casts shadows, and the piece settings (Lighting Type). Change those on any frame and they change everywhere.
- Smooth playback and the exported MP4 glide each light from one frame to the next. "Tween to next" and "Tween all frames" make the in-between frames with the light halfway between its neighbours.
- "Change every frame at once" still makes a change on every frame (for example, brightness 50 on all frames) while each frame keeps its own light positions.
- Animations saved before this, where some frames had different lights, are repaired when opened: every frame gets the same list of lights.


P-39 CHANGES (lighting and paint animate like objects)
- Everything about lighting belongs to the frame you are on: "Lighting on/off", ambient colour and brightness, volume, rim, softness, glow, and each light's place, brightness, colour, direction and on/off.
  Change a frame and only that frame changes. Look presets also only change the frame you are on.
- A light you add (or a Look preset's lights) joins at the frame you are on, like a character: it is off in the frames before.
- Paint also belongs to each frame. In smooth playback and the MP4, paint that differs between two frames fades from one to the other, like a tween.
- "Change every frame at once" still applies a change to all frames when you want that.

P-40 CHANGES (adding something only affects the frame you add it on)
- "+ Add light", turning Lighting on, and Look presets: the lights are on only in the frame you are on. The other frames keep them switched off.
- Adding a character: it is in the frame you add it on only (hidden in the others).
- To carry it on: press Copy (or the + on a frame) and the new frame starts like the one you copied, or use "Enter here" / "Exit here" in the Characters panel.

P-41 CHANGES
- The window title now says "Cutout Animator P-41", so you can see which build you are running.
- Lighting panel says which frame you are lighting ("You are lighting frame 2 of 4. Only this frame changes.").
- EVERY light setting is now the frame's own: shape, weld, shadows, the light's focus and piece types, and the piece lighting types (Lighting Type), as well as place, brightness, colour, on/off and ambient. Before, shape, weld, shadows and the types changed in all frames at once.

P-42 CHANGES
- Lighting and Paint panels say in plain words which frame you are on and whether a change goes to every frame. If "Change every frame at once" is ticked, a red warning says so. It always starts unticked.
- "Tween to next" / "Tween all frames": the in-between frames take the paint of the nearer frame (they used to keep the first frame's paint).

P-43 CHANGES (every light and every object's paint is a property that slides between frames)
- A light switching on or off between two frames now fades in or out. Lighting itself switching on or off fades to or from normal full light.
- A light that changes shape or weld between frames fades the old one out while the new one fades in. Positions, brightness, range, direction, colour and flicker slide.
- "Delete light" now removes the light from the frame you are on and the frames after it (it is switched off there). The frames before keep it. When no frame uses it any more, it is removed.
- Paint panel: "Selected object's paint, this frame": Opacity, Shift left/right, Shift up/down, Size. Each frame keeps its own values for each object. Smooth playback, Tween and the MP4 slide them from frame to frame. Undo works.
- The window title says "Cutout Animator P-43".

EFFECTS STUDIO     Add pictures (or a sprite sheet), cut out each frame, save it as an effect.
                   In the Animation Studio, open Effects, place it, and choose Once or Loops.

P-22.16 CHANGES (Effects Studio: Cutout, and videos)
- New CUTOUT section at the top of the Effects Studio. "Upload file..." takes a picture OR a video. "Open the cutting tools" opens the same cutting screen
  as the Simple Rig Studio (Keep +, Erase -, Finish pen, Smart Keep, Smart Erase, Polish, Hand, Magic Pen, Pen, Lasso), working for the effect.
  Its work is kept separate from the Simple and Complex Rig studios, and it remembers its picture when you come back.
- Every piece you finish is an ANIMATION PART: it is added to the "Animation parts" list (reorder with the arrows, remove with the cross). Press "Add to the
  effect" and the parts become the frames of the effect, in that order, all at one scale so they keep their sizes relative to each other.
- A VIDEO: after Upload file the cutting screen shows the video. Scrub to a moment and press "Cut this moment" to cut pieces from it, or press
  "Add the video as effect frames" to use the whole video as frames (pictures per second slider, up to 60 frames spread over the video).
- "Add pictures or video..." in the Frames section now also takes videos (same pictures-per-second slider).
- Fixed a harmless error at start-up (a piece picture that was still loading when the first frame was drawn).

P-49 CHANGES (Effects Studio: cutouts into frames)
- Cutouts no longer drop into the workspace by themselves. Every piece you cut waits in a Cutouts panel at the top of the Effects Studio.
- Press "Add a frame" for an empty frame, then click a cutout to put it in that frame. Add the next frame, click the next cutout, and so on.
  "A frame for every cutout" is the quick way: one frame per cutout, in order.
- Move a placed cutout by dragging it. Turn it by dragging the round handle above it (hold Shift to turn in steps). The Selected cutout box also has Turn and Size sliders, Flip, Centre and "Remove from frame".
- All cutouts keep their size next to each other. The frame before is shown faintly so you can line things up. A frame can hold more than one cutout (click another cutout while the frame is selected).
- In the cutting screen, "Add to the effect" is now "Done: go to the cutouts". It only goes back, it does not put anything in a frame.
- The erase, restore and click-to-remove tools still work: using one on a frame turns its cutouts into plain pixels first.

RIGHT-CLICK MENU: DELETE, EFFECTS, LIGHTS, PAINT, FRAMES, AND EFFECT SIZING
- Right-click the stage (without dragging) for the circle menu. Besides Pin, the quick tools, Copy, Paste, Undo and Redo it now has four more buttons: Effects, Lights, Paint and Frames.
  Each opens a smaller circle of actions for that job, with a Back button.
- Delete in the first circle deletes whatever you right-clicked: a light (right-click right on its dot), an effect (when no limb is under the pointer), a limb, or the frame.
- Effects circle: Add effect here (the effect you picked in Effects, starting on this frame), Delete effect, Bigger, Smaller, Grows, Shrinks, Starts here (on this frame), Loop / Play once, and a shortcut to the Effects panel.
  The buttons that act on an effect work when you right-click right on that effect.
- Lights circle: Add light here (it is added to every frame; on this frame it sits where you clicked), Delete light (from every frame), Turn off / Turn on (this light, this frame), Brighter, Dimmer,
  Lighting on / off, and a shortcut to the Lighting panel. Right-click right on a light's dot to act on that light.
- Paint circle: Paint object, Paint background, Stop painting, and a shortcut to the Paint panel.
- Frames circle: Copy frame, Blank frame, Delete frame and Play.
- Effect sizing: a selected effect shows a round handle on its ring in the Effects section. Drag the handle to resize the effect on the stage. In Effects there is also "Size at the end":
  100% keeps the size, below 100 the effect shrinks while it plays, above 100 it grows. It works for effects that play once and for loops, in the preview and in the exported MP4.


P-51: Properties panel on the right of the Animation Studio. Click an object and it shows and edits its Position (X/Y), Angle, Layer (order, visible), Object transformation (form, opacity, stretch, "apply to every frame"), Material (choose, light/dark, pattern size, remove) and Character loadout.
Fix: the layer buttons (To back / Back 1 / Forward 1 / To front) did nothing because the cut editor had a function with the same name. Fixed.

P-52: the Properties panel now changes with what you select. Click an object: Position, Angle, Layer, Transformation, Material, Loadout. Click a light (on the stage or in the Lighting list): Light visible, Shape, Colour, Brightness, Range, Direction, Cone angle, Flicker, position, Casts shadows, Weld to, Focus, Delete. Click an effect: Plays, Size, Size at end, Loop length, Speed, Colours, Start on this frame, Delete. The panel and the left panels edit the same things.

P-53: "Glow visibility" for every light (0 to 1, in the Lighting list and in the Properties panel). 1 = the glow you see plus the light on the objects. 0 = the glow is hidden, but the light still lights the objects. It is per frame and fades between frames like the other light values. The Glow slider in Lighting still sets how strong the glow is.

P-56: "Light on background" for every light (0 to 1, in Lighting and in the Properties panel). 1 = the light shines on the background and the characters (as before). 0 = the background only gets the ambient light, so it stays dark, while the characters are fully lit. For a horror or "lit in the dark" shot: set the ambient light dark, then set Light on background to 0. It works in the preview and in the exported video.
P-57: "Weld to" in Lighting is now a tool, not a list. Select a light, press Weld tool, and a dashed line follows your mouse from the light; click a piece and the light sticks to it, without moving. Unweld lets it go free again. The Weld tool in the Tools list now works on lights and effects too: click a light dot (or an effect ring, marked "fx"), then a piece, or a piece and then the light or effect. With the Unweld tool, one click on a welded light or effect frees it. Effects have the same Weld tool and Unweld buttons in the Effects panel and the Properties panel. A welded effect follows its piece through every frame, and dragging it with Move effect changes where it sits on that piece. Welds are saved and exported with the animation.


P-58 CHANGES (Paint section: Smudge)
- New tools in the Paint section: "Smudge" and "Restore smudge".
  Smudge: pick it, then drag on an object to push its shape around. Bend a straight line into a curve (fishing line), dent a car, bend a bar.
  Restore smudge: drag over a smudged area to put the shape back, a little at a time.
- The Brush size slider is the size of the smudge. "Smudge strength" sets how far the shape follows your pointer.
- A smudge belongs to the frame you are on, like paint. Tween and smooth playback bend the object from one frame's smudge to the next.
  A frame with no smudge counts as the straight shape, so a bend can grow from nothing.
- "Clear this object's smudge" clears it in this frame. "Clear it in every frame" clears it everywhere.
- Smudge is saved with the animation, is part of Undo, and is included in exports.


P-59 CHANGES (Complex Rig Studio: new Transformations)
- The Transformations box now works like this. Pick a constraint (bone) on the map: its list shows "Prime Transformation" (the first picture on it) and any Transformation 2, 3 or 4.
- "Create new transformation +" adds "Transformation 2: Null". The Prime picture turns 50% see-through and the other transformations are hidden.
- Click a cutout card in Parts: a box asks Set "Right face" Cutout as Transformation 2? Press Yes (or "Nah, nvm" to cancel). The cutout lands on the same joint and the same place as the Prime one. Move, resize and turn it to line it up with the faded Prime picture.
- Only the transformation you are working on is drawn on the map. Click a row to switch. Click Prime to see Prime alone.
- Name box renames the selected transformation. "Remove this transformation" sends its cutout back to Parts.
- A second picture put on the same bone is now another layer of the Prime look. It no longer turns into "Form 2" by itself. Use Create new transformation for that.
- The old "This picture is the transformation..." drop-down is hidden. Loadouts and the Animation Studio use the same transformations as before, so saved characters still work.

P-60 CHANGES (Simple Rig Studio: new Transformations)
- The Transformations box in the Simple Rig Studio (Assemble) now has the same list as the Complex Rig one: Prime Transformation, Transformation 2 to 4, and "Create new transformation +".
- Click a piece, press Create: "Transformation 2: Null" appears, the Prime piece goes 50% see-through and the other transformations are hidden. Click the piece that should be Transformation 2 (on the stage or in the Pieces list) and answer the box: Set "Right Face" Cutout as Transformation 2? Yes / Nah, nvm.
- The new transformation keeps where it is: move it until it lines up with the faded Prime one. It always shares the joint dot of the Prime one, also while you move either piece.
- Click a row to see only that transformation. Name box and "Remove this transformation" work on the selected row.
- The old "Selected piece is... as look 2" drop-downs and four name boxes are gone. Saved characters, loadouts and the Animation Studio work as before.

P-61 CHANGES (new Loadouts, in the Simple Rig, Complex Rig and Properties panel)
- Loadouts are now a list: "Loadout 1: Name" with a SET button on each row, and "Create New Loadout +" under it.
- Set every piece (or constraint) to the transformation you want, using the Transformations list. Press "Create New Loadout +": a new loadout is made from how everything looks now. Rename it in the name box.
- Click a loadout to see it on the stage (every piece switches to its transformation).
- SET asks: Set these transformation under "Right look"? Yes stores the current looks of all pieces in that loadout.
- Pieces now keep the transformation you gave them, so you can set up each one by hand. Only the piece you are lining up is shown with a faded Prime picture.
- New characters start with one loadout, "Default". Old characters keep theirs.
- Animation Studio: the Properties panel always shows "Character loadout" (whichever limb is selected, even none). Pick a loadout and press This frame or Every frame to change the whole character.
- The old "Set every piece to" and per-piece loadout rows are gone.

P-62: in the Properties panel, Character loadout now sits right under Object transformation (above Material).

P-69 CHANGES (Background Studio)
- New tab: Background Studio. Upload pictures (button, or drag them onto the stage). Every picture is kept in My backgrounds on your computer, with a name you can change.
- The stage shows your animation's frame as a bright box (same size as the Animation Studio's frame), so you see exactly what the background will look like behind the characters.
  Drag the picture to move it, use the mouse wheel or the Size slider to resize it. The faint part outside the box is not shown in the animation.
- "Use in the Animation Studio" sets it as the background with the position and size you chose. "Delete this background" removes it from the library (animations that already use it keep their copy).
- In the Animation Studio, Scene > "From my backgrounds..." picks any saved background in one click, and the "Background Studio" button next to it opens the studio.
- Backgrounds are shrunk to at most 1920 pixels on the long side so animations stay small. The library holds up to 60 pictures.

P-70 CHANGES (Background Studio)
- Combine pictures into ONE background: "Combine pictures into one scene..." takes several pictures at once and lays them side by side. In the Scene box you can Add pictures (to the right, or on top of each other), Add from my backgrounds, change the scene size, bring pictures forward or send them back, and change a picture's size, turn, opacity, flip or copy it. Drag a picture on the stage to move it, mouse wheel to resize it. The dashed orange box shows where the animation frame sits on the scene. The finished scene is one picture, so it works everywhere a background works. "Place in the frame" is the old view for moving and sizing the finished scene behind the frame. A scene can hold 16 pictures and be up to 4000 x 4000.
- Cutout Studio (button in the Scene box, for the selected picture): Erase, Bring back, Magic wand (remove a colour area, or keep only that area, with a colour range and an Everywhere option), Lasso (keep inside = cut an object out, or remove inside), Undo, Reset, and Fill removed area (paints the empty parts with colours from around them). "Replace the picture" puts the result back in the scene; "New picture from cutout" keeps the original and puts the cutout on top as a new picture, exactly where it was, so you can move it.
- Any single picture can be opened in the Cutout Studio or have pictures added to it: it simply becomes a scene with one picture.

P-71 CHANGES (Animation Studio, Scene)
- New "Background layers" box under Scene. Layer 1 is the Background image (it never moves). "+ Add new layer" (from My backgrounds, or from a file) adds layer 2, 3, ... up to 6. Every layer has its own Scroll speed (0% = never moves, 20% = barely moves, 100% = moves as much as the scroll), Fit (full width on the bottom / middle / top edge, or cover the whole frame), Repeat sideways, Size, Left and right, Up and down, Opacity, Hide/Show, name, and Move to front / back. Mountains and floors work best as cutouts (Background Studio > Cutout Studio) so there is empty space above them.
- Scroll the layers: every frame has a scroll position (left and right, up and down) and the layers glide between frames like the rest of the animation. Characters do not move with the scroll, so a walking character stays in the frame while the world slides past. "Spread over all frames" makes the scroll steady from the first frame to the last. In a Loop animation the scroll carries on round the end of the loop, so with Repeat sideways the layers can scroll forever.
- Layers and scroll are saved with the animation and drawn in the exported video.
