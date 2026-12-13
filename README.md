# Low Poly Characters: 55 Rigged & Animated 3D People, low poly 3D models in glTF/GLB (CC0)

🇬🇧 **English** · 🇧🇷 [Português](README.pt-BR.md) · 🇪🇸 [Español](README.es.md)

![Mosaic with the 55 low poly characters: mentor in an orange jacket, driver in a red racing suit, radio host with headphones around her neck, team bosses, farmer in a straw hat, co-drivers, drivers and spectators, standing, waving, pointing and celebrating](docs/low-poly-characters-mosaic.jpg)

https://github.com/user-attachments/assets/454a0fd4-6030-475d-be28-dcad4c6c4e82

▶️ **[Watch the video on YouTube](https://www.youtube.com/watch?v=eIVCH-eMBsg)** · ⬇️ **[Download the zip from the pack page](https://kkyqr.itch.io/low-poly-characters-rigged-animated)** (free, optional donation)

**Low Poly Characters: Rigged & Animated 3D People** is a free collection of 55 rigged low poly 3D characters with animations and the retro look of 32-bit games, ready for real-time games: 31 named characters (story characters, rally co-drivers and drivers) and 24 crowd variations. Each character is a binary glTF 2.0 file (`.glb`) of 231 to 378 KB with **one continuous skinned mesh** of 1,058 to 1,806 triangles, the **same 19-bone humanoid skeleton** in all of them (A-pose at rest, up to 4 bones per vertex), a 256×512 px texture painted by code, with face, clothes and hair in pixels, baked light and shadow and "nearest" filtering, and **10 looping animations** on the skeleton: idle, walk, run, push, celebrate, wave, jump, sit, crowd cheer, point. They were made for a rally game; names, faces and clothes are made up, with no brand, logo or real person.

## At a glance

| | |
|---|---|
| Characters | 55: story characters (10) · co-drivers (5) · rally drivers (16) · crowd (24) |
| Format | binary glTF 2.0 (`.glb`), one character per file, texture embedded (also as PNG in `textures/`) |
| Mesh | one continuous skinned mesh (no loose parts at the joints), 1,058 to 1,806 triangles (average 1,438); hair, nose, ears and accessories attached to the head in the same mesh |
| Skeleton | 19 bones, the same in all of them, A-pose at rest, up to 4 bones per vertex |
| Animations | 10 looping clips on the skeleton, sampled at 15 frames per second |
| Texture | 256×512 px per character, "nearest" filtering (crisp pixels), baked light and occlusion; the bottom half has the face at high resolution and eye and mouth frames for expressions (blinking, talking, smiling) |
| Expressions | cast (31): 4 morph targets on the mesh (`boca` opens the jaw, `sorriso` smiles, `sobrancelha` raises the eyebrows, `franze` frowns), names in `extras.targetNames`; the crowd has none |
| File size | 231 to 378 KB |
| Scale and axes | meters, Y up, facing +Z, origin on the ground between the feet, 1.57 to 1.94 m tall (with hair and hat) |
| Catalog | [`catalog.json`](catalog.json): name, section, description, file, triangles, size and height of every character, in English and Portuguese, plus the skeleton and the clips |
| Author | Kayque Rotondo |
| License | public domain, [CC0 1.0](LICENSE) |

## Animations

![Pose sheet: one character in six frames of each of the 10 clips](docs/animation-pose-sheet.jpg)

| Clip | Meaning | Duration | What it does |
|---|---|---|---|
| `parado` | idle | 3.20 s | standing still breathing, shifts weight between legs and looks around |
| `andar` | walk | 1.00 s | walk cycle in place (1.37 m per cycle: 1.37 m/s) |
| `correr` | run | 0.67 s | run in place (2.2 m per cycle: 3.3 m/s) |
| `empurrar` | push | 1.33 s | pushing a car with both hands, taking short steps (0.75 m/s) |
| `comemorar` | celebrate | 0.80 s | jumping with arms up |
| `acenar` | wave | 1.60 s | waving with the right hand |
| `pular` | jump | 1.20 s | crouches, jumps and lands in place |
| `sentar` | sit | 3.20 s | seated (seat at ~0.45 m), gesturing and looking around |
| `torcer` | crowd cheer | 1.20 s | cheering with arms up, bouncing |
| `apontar` | point | 2.40 s | pointing forward with the right hand, the other on the hip |

All the clips animate the rotation of every bone (and the position of `Quadril`, the hips), so switching from one to another never leaves a leftover pose. Walk, run and push are done in place: move the character through the game at the indicated speed. Clip and bone names are in Portuguese; the tables here give the meaning.

## Story characters

The mentor, the rival driver, the radio host, the team bosses, the rival team owner, the head mechanic and the farmer at the farm gate. 10 characters.

| Preview (front and 3/4) | Character | Triangles | Size |
|---|---|---|---|
| <img src="previews/mentor_zelia.jpg" width="240" alt="Zélia Brandão, low poly character: Mentor, head of Oficina Brandão: open orange jacket over a navy blue T-shirt, jeans, boots, short gray hair, glasses on her forehead, rag on her shoulder."> | **Zélia Brandão**<br>[`mentor_zelia.glb`](models/mentor_zelia.glb)<br>Mentor, head of Oficina Brandão: open orange jacket over a navy blue T-shirt, jeans, boots, short gray hair, glasses on her forehead, rag on her shoulder.<br>[poses](previews/mentor_zelia_poses.jpg) | 1,750 | 367.7 KB |
| <img src="previews/rival_driver_breno.jpg" width="240" alt="Breno Cardim, low poly character: Rival driver: red racing suit with white stripes, shoes, chestnut quiff."> | **Breno Cardim**<br>[`rival_driver_breno.glb`](models/rival_driver_breno.glb)<br>Rival driver: red racing suit with white stripes, shoes, chestnut quiff.<br>[poses](previews/rival_driver_breno_poses.jpg) | 1,570 | 331.3 KB |
| <img src="previews/radio_host_lu.jpg" width="240" alt="Lu Arantes, low poly character: Radio host: light blue button-up shirt, jeans, sneakers, dark curly hair, headband, headphones around her neck."> | **Lu Arantes**<br>[`radio_host_lu.glb`](models/radio_host_lu.glb)<br>Radio host: light blue button-up shirt, jeans, sneakers, dark curly hair, headband, headphones around her neck.<br>[poses](previews/radio_host_lu_poses.jpg) | 1,726 | 343.9 KB |
| <img src="previews/driver_academy_head_rafa.jpg" width="240" alt="Rafa Okumura, low poly character: Head of a young drivers program: red polo shirt with a beige collar, navy blue dress pants, sneakers, spiky dark hair, glasses."> | **Rafa Okumura**<br>[`driver_academy_head_rafa.glb`](models/driver_academy_head_rafa.glb)<br>Head of a young drivers program: red polo shirt with a beige collar, navy blue dress pants, sneakers, spiky dark hair, glasses.<br>[poses](previews/driver_academy_head_rafa_poses.jpg) | 1,614 | 330.7 KB |
| <img src="previews/privateer_team_founder_tiao.jpg" width="240" alt="Tião Mourão, low poly character: Founder of a collective of independent drivers: green short-sleeved button-up shirt, brown dress pants, boots, mustache, cap."> | **Tião Mourão**<br>[`privateer_team_founder_tiao.glb`](models/privateer_team_founder_tiao.glb)<br>Founder of a collective of independent drivers: green short-sleeved button-up shirt, brown dress pants, boots, mustache, cap.<br>[poses](previews/privateer_team_founder_tiao_poses.jpg) | 1,558 | 326.3 KB |
| <img src="previews/team_director_marta.jpg" width="240" alt="Marta Quintela, low poly character: Team director: purple blazer over a white shirt, purple dress pants, shoes, dark bun."> | **Marta Quintela**<br>[`team_director_marta.glb`](models/team_director_marta.glb)<br>Team director: purple blazer over a white shirt, purple dress pants, shoes, dark bun.<br>[poses](previews/team_director_marta_poses.jpg) | 1,606 | 332.5 KB |
| <img src="previews/rival_team_owner_augusto.jpg" width="240" alt="Augusto Cardim, low poly character: Rival team owner: beige blazer with a burgundy tie, brown dress pants, shoes, white quiff, mustache."> | **Augusto Cardim**<br>[`rival_team_owner_augusto.glb`](models/rival_team_owner_augusto.glb)<br>Rival team owner: beige blazer with a burgundy tie, brown dress pants, shoes, white quiff, mustache.<br>[poses](previews/rival_team_owner_augusto_poses.jpg) | 1,570 | 332.9 KB |
| <img src="previews/head_mechanic_dito.jpg" width="240" alt="Dito, low poly character: Head mechanic: navy blue team overalls with blue stripes, boots, gloves, short gray hair, mustache."> | **Dito**<br>[`head_mechanic_dito.glb`](models/head_mechanic_dito.glb)<br>Head mechanic: navy blue team overalls with blue stripes, boots, gloves, short gray hair, mustache.<br>[poses](previews/head_mechanic_dito_poses.jpg) | 1,570 | 309.8 KB |
| <img src="previews/team_boss_rosa.jpg" width="240" alt="Rosa, low poly character: Team boss: orange polo shirt with a navy blue collar, jeans, sneakers, dark ponytail."> | **Rosa**<br>[`team_boss_rosa.glb`](models/team_boss_rosa.glb)<br>Team boss: orange polo shirt with a navy blue collar, jeans, sneakers, dark ponytail.<br>[poses](previews/team_boss_rosa_poses.jpg) | 1,630 | 333.8 KB |
| <img src="previews/farmer_bento.jpg" width="240" alt="Seu Bento, low poly character: Smallholder at the farm gate: beige button-up shirt, jeans, boots, straw hat."> | **Seu Bento**<br>[`farmer_bento.glb`](models/farmer_bento.glb)<br>Smallholder at the farm gate: beige button-up shirt, jeans, boots, straw hat.<br>[poses](previews/farmer_bento_poses.jpg) | 1,702 | 338.1 KB |

## Co-drivers

Five rally co-drivers, in team overalls and headsets. 5 characters.

| Preview (front and 3/4) | Character | Triangles | Size |
|---|---|---|---|
| <img src="previews/co_driver_caetano.jpg" width="240" alt="Caetano Brito, low poly character: Co-driver: orange team overalls with navy blue stripes, boots, short dark hair, headset."> | **Caetano Brito**<br>[`co_driver_caetano.glb`](models/co_driver_caetano.glb)<br>Co-driver: orange team overalls with navy blue stripes, boots, short dark hair, headset.<br>[poses](previews/co_driver_caetano_poses.jpg) | 1,690 | 340.5 KB |
| <img src="previews/co_driver_ines.jpg" width="240" alt="Inês Valadares, low poly character: Co-driver: navy blue team overalls with white stripes, boots, chestnut ponytail, headset."> | **Inês Valadares**<br>[`co_driver_ines.glb`](models/co_driver_ines.glb)<br>Co-driver: navy blue team overalls with white stripes, boots, chestnut ponytail, headset.<br>[poses](previews/co_driver_ines_poses.jpg) | 1,750 | 360.4 KB |
| <img src="previews/co_driver_cody.jpg" width="240" alt="Cody Harlan, low poly character: Co-driver: red team overalls with white stripes, boots, short blond hair."> | **Cody Harlan**<br>[`co_driver_cody.glb`](models/co_driver_cody.glb)<br>Co-driver: red team overalls with white stripes, boots, short blond hair.<br>[poses](previews/co_driver_cody_poses.jpg) | 1,570 | 338.5 KB |
| <img src="previews/co_driver_fiona.jpg" width="240" alt="Fiona Ashworth, low poly character: Co-driver: green team overalls with beige stripes, boots, chestnut curly hair, headset."> | **Fiona Ashworth**<br>[`co_driver_fiona.glb`](models/co_driver_fiona.glb)<br>Co-driver: green team overalls with beige stripes, boots, chestnut curly hair, headset.<br>[poses](previews/co_driver_fiona_poses.jpg) | 1,726 | 363.4 KB |
| <img src="previews/co_driver_lucia.jpg" width="240" alt="Lucía Moraleda, low poly character: Co-driver: yellow team overalls with black stripes, boots, dark braid."> | **Lucía Moraleda**<br>[`co_driver_lucia.glb`](models/co_driver_lucia.glb)<br>Co-driver: yellow team overalls with black stripes, boots, dark braid.<br>[poses](previews/co_driver_lucia_poses.jpg) | 1,726 | 330.4 KB |

## Rally drivers

Sixteen rally driver avatars (8 men, 8 women, 22 to 58 years old), in racing suits, with varied faces, skin tones and hairstyles. Their faces are painted in full (shading, lips and beard in the texture itself), from AI-generated portraits adjusted to the face frame, with big cartoon-style eyes and expression frames (talking, laughing, surprised, angry). 16 characters.

| Preview (front and 3/4) | Character | Triangles | Size |
|---|---|---|---|
| <img src="previews/rally_driver_man_01.jpg" width="240" alt="Rally driver, man 01, low poly character: Driver avatar (man, 22 years old): orange racing suit with navy blue stripes, shoes, spiky dark hair."> | **Rally driver, man 01**<br>[`rally_driver_man_01.glb`](models/rally_driver_man_01.glb)<br>Driver avatar (man, 22 years old): orange racing suit with navy blue stripes, shoes, spiky dark hair.<br>[poses](previews/rally_driver_man_01_poses.jpg) | 1,614 | 372.0 KB |
| <img src="previews/rally_driver_woman_01.jpg" width="240" alt="Rally driver, woman 01, low poly character: Driver avatar (woman, 25 years old): orange racing suit with navy blue stripes, shoes, dark curly hair."> | **Rally driver, woman 01**<br>[`rally_driver_woman_01.glb`](models/rally_driver_woman_01.glb)<br>Driver avatar (woman, 25 years old): orange racing suit with navy blue stripes, shoes, dark curly hair.<br>[poses](previews/rally_driver_woman_01_poses.jpg) | 1,686 | 366.9 KB |
| <img src="previews/rally_driver_man_02.jpg" width="240" alt="Rally driver, man 02, low poly character: Driver avatar (man, 30 years old): blue racing suit with white stripes, shoes, bald."> | **Rally driver, man 02**<br>[`rally_driver_man_02.glb`](models/rally_driver_man_02.glb)<br>Driver avatar (man, 30 years old): blue racing suit with white stripes, shoes, bald.<br>[poses](previews/rally_driver_man_02_poses.jpg) | 1,462 | 339.8 KB |
| <img src="previews/rally_driver_woman_02.jpg" width="240" alt="Rally driver, woman 02, low poly character: Driver avatar (woman, 34 years old): navy blue racing suit with white stripes, shoes, dark bob."> | **Rally driver, woman 02**<br>[`rally_driver_woman_02.glb`](models/rally_driver_woman_02.glb)<br>Driver avatar (woman, 34 years old): navy blue racing suit with white stripes, shoes, dark bob.<br>[poses](previews/rally_driver_woman_02_poses.jpg) | 1,570 | 354.8 KB |
| <img src="previews/rally_driver_man_03.jpg" width="240" alt="Rally driver, man 03, low poly character: Driver avatar (man, 45 years old): green racing suit with yellow stripes, shoes, blond quiff, beard."> | **Rally driver, man 03**<br>[`rally_driver_man_03.glb`](models/rally_driver_man_03.glb)<br>Driver avatar (man, 45 years old): green racing suit with yellow stripes, shoes, blond quiff, beard.<br>[poses](previews/rally_driver_man_03_poses.jpg) | 1,570 | 372.6 KB |
| <img src="previews/rally_driver_woman_03.jpg" width="240" alt="Rally driver, woman 03, low poly character: Driver avatar (woman, 48 years old): green racing suit with orange stripes, shoes, long red hair."> | **Rally driver, woman 03**<br>[`rally_driver_woman_03.glb`](models/rally_driver_woman_03.glb)<br>Driver avatar (woman, 48 years old): green racing suit with orange stripes, shoes, long red hair.<br>[poses](previews/rally_driver_woman_03_poses.jpg) | 1,570 | 371.9 KB |
| <img src="previews/rally_driver_man_04.jpg" width="240" alt="Rally driver, man 04, low poly character: Driver avatar (man, 27 years old): white racing suit with orange stripes, shoes, short dark hair."> | **Rally driver, man 04**<br>[`rally_driver_man_04.glb`](models/rally_driver_man_04.glb)<br>Driver avatar (man, 27 years old): white racing suit with orange stripes, shoes, short dark hair.<br>[poses](previews/rally_driver_man_04_poses.jpg) | 1,570 | 362.5 KB |
| <img src="previews/rally_driver_woman_04.jpg" width="240" alt="Rally driver, woman 04, low poly character: Driver avatar (woman, 29 years old): blue racing suit with white stripes, shoes, dark braid."> | **Rally driver, woman 04**<br>[`rally_driver_woman_04.glb`](models/rally_driver_woman_04.glb)<br>Driver avatar (woman, 29 years old): blue racing suit with white stripes, shoes, dark braid.<br>[poses](previews/rally_driver_woman_04_poses.jpg) | 1,806 | 371.8 KB |
| <img src="previews/rally_driver_man_05.jpg" width="240" alt="Rally driver, man 05, low poly character: Driver avatar (man, 38 years old): yellow racing suit with navy blue stripes, shoes, dark curly hair, beard."> | **Rally driver, man 05**<br>[`rally_driver_man_05.glb`](models/rally_driver_man_05.glb)<br>Driver avatar (man, 38 years old): yellow racing suit with navy blue stripes, shoes, dark curly hair, beard.<br>[poses](previews/rally_driver_man_05_poses.jpg) | 1,570 | 360.1 KB |
| <img src="previews/rally_driver_woman_05.jpg" width="240" alt="Rally driver, woman 05, low poly character: Driver avatar (woman, 22 years old): pink racing suit with black stripes, shoes, chestnut ponytail."> | **Rally driver, woman 05**<br>[`rally_driver_woman_05.glb`](models/rally_driver_woman_05.glb)<br>Driver avatar (woman, 22 years old): pink racing suit with black stripes, shoes, chestnut ponytail.<br>[poses](previews/rally_driver_woman_05_poses.jpg) | 1,710 | 375.5 KB |
| <img src="previews/rally_driver_man_06.jpg" width="240" alt="Rally driver, man 06, low poly character: Driver avatar (man, 56 years old): black racing suit with red stripes, shoes, gray quiff, beard."> | **Rally driver, man 06**<br>[`rally_driver_man_06.glb`](models/rally_driver_man_06.glb)<br>Driver avatar (man, 56 years old): black racing suit with red stripes, shoes, gray quiff, beard.<br>[poses](previews/rally_driver_man_06_poses.jpg) | 1,570 | 349.5 KB |
| <img src="previews/rally_driver_woman_06.jpg" width="240" alt="Rally driver, woman 06, low poly character: Driver avatar (woman, 41 years old): yellow racing suit with navy blue stripes, shoes, long dark hair."> | **Rally driver, woman 06**<br>[`rally_driver_woman_06.glb`](models/rally_driver_woman_06.glb)<br>Driver avatar (woman, 41 years old): yellow racing suit with navy blue stripes, shoes, long dark hair.<br>[poses](previews/rally_driver_woman_06_poses.jpg) | 1,570 | 342.3 KB |
| <img src="previews/rally_driver_man_07.jpg" width="240" alt="Rally driver, man 07, low poly character: Driver avatar (man, 33 years old): red racing suit with white stripes, shoes, short dark hair, beard."> | **Rally driver, man 07**<br>[`rally_driver_man_07.glb`](models/rally_driver_man_07.glb)<br>Driver avatar (man, 33 years old): red racing suit with white stripes, shoes, short dark hair, beard.<br>[poses](previews/rally_driver_man_07_poses.jpg) | 1,570 | 360.1 KB |
| <img src="previews/rally_driver_woman_07.jpg" width="240" alt="Rally driver, woman 07, low poly character: Driver avatar (woman, 58 years old): light blue racing suit with white stripes, shoes, white bun, glasses."> | **Rally driver, woman 07**<br>[`rally_driver_woman_07.glb`](models/rally_driver_woman_07.glb)<br>Driver avatar (woman, 58 years old): light blue racing suit with white stripes, shoes, white bun, glasses.<br>[poses](previews/rally_driver_woman_07_poses.jpg) | 1,686 | 378.4 KB |
| <img src="previews/rally_driver_man_08.jpg" width="240" alt="Rally driver, man 08, low poly character: Driver avatar (man, 24 years old): purple racing suit with white stripes, shoes, dark ponytail."> | **Rally driver, man 08**<br>[`rally_driver_man_08.glb`](models/rally_driver_man_08.glb)<br>Driver avatar (man, 24 years old): purple racing suit with white stripes, shoes, dark ponytail.<br>[poses](previews/rally_driver_man_08_poses.jpg) | 1,630 | 361.7 KB |
| <img src="previews/rally_driver_woman_08.jpg" width="240" alt="Rally driver, woman 08, low poly character: Driver avatar (woman, 31 years old): red racing suit with white stripes, shoes, red bob."> | **Rally driver, woman 08**<br>[`rally_driver_woman_08.glb`](models/rally_driver_woman_08.glb)<br>Driver avatar (woman, 31 years old): red racing suit with white stripes, shoes, red bob.<br>[poses](previews/rally_driver_woman_08_poses.jpg) | 1,570 | 361.1 KB |

## Crowd

Variations for spectators, marshals, mechanics and extras: combinations of face, clothes, pants, footwear, hairstyle and accessories. 24 characters.

| Preview (front and 3/4) | Character | Triangles | Size |
|---|---|---|---|
| <img src="previews/crowd_spectator_man_blue_tshirt.jpg" width="240" alt="Spectator, man in a blue T-shirt, low poly character: Man in the crowd: blue T-shirt, jeans, sneakers, short dark hair."> | **Spectator, man in a blue T-shirt**<br>[`crowd_spectator_man_blue_tshirt.glb`](models/crowd_spectator_man_blue_tshirt.glb)<br>Man in the crowd: blue T-shirt, jeans, sneakers, short dark hair.<br>[poses](previews/crowd_spectator_man_blue_tshirt_poses.jpg) | 1,166 | 261.0 KB |
| <img src="previews/crowd_spectator_woman_green_polo.jpg" width="240" alt="Spectator, woman in a green polo shirt, low poly character: Woman in the crowd: green polo shirt with a white collar, jeans, sneakers, dark ponytail."> | **Spectator, woman in a green polo shirt**<br>[`crowd_spectator_woman_green_polo.glb`](models/crowd_spectator_woman_green_polo.glb)<br>Woman in the crowd: green polo shirt with a white collar, jeans, sneakers, dark ponytail.<br>[poses](previews/crowd_spectator_woman_green_polo_poses.jpg) | 1,226 | 250.0 KB |
| <img src="previews/crowd_spectator_old_man_straw_hat.jpg" width="240" alt="Spectator, older man in a straw hat, low poly character: Older man in the crowd: light blue button-up shirt, brown dress pants, boots, straw hat."> | **Spectator, older man in a straw hat**<br>[`crowd_spectator_old_man_straw_hat.glb`](models/crowd_spectator_old_man_straw_hat.glb)<br>Older man in the crowd: light blue button-up shirt, brown dress pants, boots, straw hat.<br>[poses](previews/crowd_spectator_old_man_straw_hat_poses.jpg) | 1,190 | 261.7 KB |
| <img src="previews/crowd_spectator_old_woman_navy_blazer.jpg" width="240" alt="Spectator, older woman in a navy blazer, low poly character: Older woman in the crowd: navy blue blazer over a white shirt, navy blue dress pants, shoes, gray bun, glasses."> | **Spectator, older woman in a navy blazer**<br>[`crowd_spectator_old_woman_navy_blazer.glb`](models/crowd_spectator_old_woman_navy_blazer.glb)<br>Older woman in the crowd: navy blue blazer over a white shirt, navy blue dress pants, shoes, gray bun, glasses.<br>[poses](previews/crowd_spectator_old_woman_navy_blazer_poses.jpg) | 1,202 | 264.6 KB |
| <img src="previews/crowd_spectator_man_gray_jacket.jpg" width="240" alt="Spectator, man in a gray jacket, low poly character: Man in the crowd: open gray jacket over a red T-shirt, jeans, boots, chestnut quiff, beard."> | **Spectator, man in a gray jacket**<br>[`crowd_spectator_man_gray_jacket.glb`](models/crowd_spectator_man_gray_jacket.glb)<br>Man in the crowd: open gray jacket over a red T-shirt, jeans, boots, chestnut quiff, beard.<br>[poses](previews/crowd_spectator_man_gray_jacket_poses.jpg) | 1,166 | 254.2 KB |
| <img src="previews/crowd_marshal_man_orange_vest.jpg" width="240" alt="Marshal, man in an orange reflective vest, low poly character: Man in the crowd: orange reflective vest over a blue shirt, navy blue dress pants, boots, bald, headset."> | **Marshal, man in an orange reflective vest**<br>[`crowd_marshal_man_orange_vest.glb`](models/crowd_marshal_man_orange_vest.glb)<br>Man in the crowd: orange reflective vest over a blue shirt, navy blue dress pants, boots, bald, headset.<br>[poses](previews/crowd_marshal_man_orange_vest_poses.jpg) | 1,178 | 254.5 KB |
| <img src="previews/crowd_spectator_man_red_tshirt_shorts.jpg" width="240" alt="Spectator, man in a red T-shirt and shorts, low poly character: Man in the crowd: red T-shirt, navy blue shorts, sneakers, spiky chestnut hair, headphones around his neck."> | **Spectator, man in a red T-shirt and shorts**<br>[`crowd_spectator_man_red_tshirt_shorts.glb`](models/crowd_spectator_man_red_tshirt_shorts.glb)<br>Man in the crowd: red T-shirt, navy blue shorts, sneakers, spiky chestnut hair, headphones around his neck.<br>[poses](previews/crowd_spectator_man_red_tshirt_shorts_poses.jpg) | 1,306 | 283.0 KB |
| <img src="previews/crowd_mechanic_man_navy_overalls.jpg" width="240" alt="Mechanic, man in navy blue overalls, low poly character: Man in the crowd: navy blue team overalls with orange stripes, boots, gloves, short chestnut hair, mustache."> | **Mechanic, man in navy blue overalls**<br>[`crowd_mechanic_man_navy_overalls.glb`](models/crowd_mechanic_man_navy_overalls.glb)<br>Man in the crowd: navy blue team overalls with orange stripes, boots, gloves, short chestnut hair, mustache.<br>[poses](previews/crowd_mechanic_man_navy_overalls_poses.jpg) | 1,166 | 238.9 KB |
| <img src="previews/crowd_spectator_woman_purple_jacket.jpg" width="240" alt="Spectator, woman in a purple jacket, low poly character: Woman in the crowd: open purple jacket over a white T-shirt, jeans, boots, dark curly hair, headband."> | **Spectator, woman in a purple jacket**<br>[`crowd_spectator_woman_purple_jacket.glb`](models/crowd_spectator_woman_purple_jacket.glb)<br>Woman in the crowd: open purple jacket over a white T-shirt, jeans, boots, dark curly hair, headband.<br>[poses](previews/crowd_spectator_woman_purple_jacket_poses.jpg) | 1,226 | 258.0 KB |
| <img src="previews/crowd_spectator_man_white_polo.jpg" width="240" alt="Spectator, man in a white polo shirt, low poly character: Man in the crowd: white polo shirt with a navy blue collar, gray dress pants, shoes, short dark hair, glasses."> | **Spectator, man in a white polo shirt**<br>[`crowd_spectator_man_white_polo.glb`](models/crowd_spectator_man_white_polo.glb)<br>Man in the crowd: white polo shirt with a navy blue collar, gray dress pants, shoes, short dark hair, glasses.<br>[poses](previews/crowd_spectator_man_white_polo_poses.jpg) | 1,166 | 249.1 KB |
| <img src="previews/crowd_spectator_old_man_green_tshirt_cap.jpg" width="240" alt="Spectator, older man in a green T-shirt and cap, low poly character: Older man in the crowd: green T-shirt, brown shorts, shoes, mustache, cap."> | **Spectator, older man in a green T-shirt and cap**<br>[`crowd_spectator_old_man_green_tshirt_cap.glb`](models/crowd_spectator_old_man_green_tshirt_cap.glb)<br>Older man in the crowd: green T-shirt, brown shorts, shoes, mustache, cap.<br>[poses](previews/crowd_spectator_old_man_green_tshirt_cap_poses.jpg) | 1,154 | 263.7 KB |
| <img src="previews/crowd_spectator_old_woman_headscarf.jpg" width="240" alt="Spectator, older woman in a headscarf, low poly character: Older woman in the crowd: orange button-up shirt, jeans, sneakers, headscarf."> | **Spectator, older woman in a headscarf**<br>[`crowd_spectator_old_woman_headscarf.glb`](models/crowd_spectator_old_woman_headscarf.glb)<br>Older woman in the crowd: orange button-up shirt, jeans, sneakers, headscarf.<br>[poses](previews/crowd_spectator_old_woman_headscarf_poses.jpg) | 1,166 | 248.9 KB |
| <img src="previews/crowd_driver_man_blue_racing_suit.jpg" width="240" alt="Driver in the crowd, man in a blue racing suit, low poly character: Man in the crowd: blue racing suit with white stripes, shoes, short dark hair."> | **Driver in the crowd, man in a blue racing suit**<br>[`crowd_driver_man_blue_racing_suit.glb`](models/crowd_driver_man_blue_racing_suit.glb)<br>Man in the crowd: blue racing suit with white stripes, shoes, short dark hair.<br>[poses](previews/crowd_driver_man_blue_racing_suit_poses.jpg) | 1,166 | 258.7 KB |
| <img src="previews/crowd_driver_woman_green_racing_suit.jpg" width="240" alt="Driver in the crowd, woman in a green racing suit, low poly character: Woman in the crowd: green racing suit with yellow stripes, shoes, chestnut braid."> | **Driver in the crowd, woman in a green racing suit**<br>[`crowd_driver_woman_green_racing_suit.glb`](models/crowd_driver_woman_green_racing_suit.glb)<br>Woman in the crowd: green racing suit with yellow stripes, shoes, chestnut braid.<br>[poses](previews/crowd_driver_woman_green_racing_suit_poses.jpg) | 1,322 | 271.3 KB |
| <img src="previews/crowd_spectator_man_red_shirt_cap.jpg" width="240" alt="Spectator, man in a red shirt and cap, low poly character: Man in the crowd: red button-up shirt, jeans, boots, beard, cap."> | **Spectator, man in a red shirt and cap**<br>[`crowd_spectator_man_red_shirt_cap.glb`](models/crowd_spectator_man_red_shirt_cap.glb)<br>Man in the crowd: red button-up shirt, jeans, boots, beard, cap.<br>[poses](previews/crowd_spectator_man_red_shirt_cap_poses.jpg) | 1,154 | 253.3 KB |
| <img src="previews/crowd_spectator_man_green_jacket_bald.jpg" width="240" alt="Spectator, bald man in a green jacket, low poly character: Man in the crowd: open green jacket over a beige T-shirt, gray dress pants, shoes, bald, glasses on his forehead."> | **Spectator, bald man in a green jacket**<br>[`crowd_spectator_man_green_jacket_bald.glb`](models/crowd_spectator_man_green_jacket_bald.glb)<br>Man in the crowd: open green jacket over a beige T-shirt, gray dress pants, shoes, bald, glasses on his forehead.<br>[poses](previews/crowd_spectator_man_green_jacket_bald_poses.jpg) | 1,190 | 263.9 KB |
| <img src="previews/crowd_spectator_man_navy_suit_tie.jpg" width="240" alt="Spectator, man in a navy blue suit and tie, low poly character: Man in the crowd: navy blue blazer with a red tie, navy blue dress pants, shoes, chestnut quiff."> | **Spectator, man in a navy blue suit and tie**<br>[`crowd_spectator_man_navy_suit_tie.glb`](models/crowd_spectator_man_navy_suit_tie.glb)<br>Man in the crowd: navy blue blazer with a red tie, navy blue dress pants, shoes, chestnut quiff.<br>[poses](previews/crowd_spectator_man_navy_suit_tie_poses.jpg) | 1,166 | 239.6 KB |
| <img src="previews/crowd_marshal_man_red_vest.jpg" width="240" alt="Marshal, man in a red reflective vest, low poly character: Man in the crowd: red reflective vest over a white shirt, navy blue dress pants, boots, short dark hair, headset."> | **Marshal, man in a red reflective vest**<br>[`crowd_marshal_man_red_vest.glb`](models/crowd_marshal_man_red_vest.glb)<br>Man in the crowd: red reflective vest over a white shirt, navy blue dress pants, boots, short dark hair, headset.<br>[poses](previews/crowd_marshal_man_red_vest_poses.jpg) | 1,286 | 260.3 KB |
| <img src="previews/crowd_spectator_woman_pink_tshirt.jpg" width="240" alt="Spectator, woman in a pink T-shirt, low poly character: Woman in the crowd: pink T-shirt, blue shorts, sneakers, chestnut bun."> | **Spectator, woman in a pink T-shirt**<br>[`crowd_spectator_woman_pink_tshirt.glb`](models/crowd_spectator_woman_pink_tshirt.glb)<br>Woman in the crowd: pink T-shirt, blue shorts, sneakers, chestnut bun.<br>[poses](previews/crowd_spectator_woman_pink_tshirt_poses.jpg) | 1,202 | 272.2 KB |
| <img src="previews/crowd_spectator_man_green_jacket_jeans.jpg" width="240" alt="Spectator, man in a green jacket and jeans, low poly character: Man in the crowd: open green jacket over a beige T-shirt, jeans, sneakers, dark quiff."> | **Spectator, man in a green jacket and jeans**<br>[`crowd_spectator_man_green_jacket_jeans.glb`](models/crowd_spectator_man_green_jacket_jeans.glb)<br>Man in the crowd: open green jacket over a beige T-shirt, jeans, sneakers, dark quiff.<br>[poses](previews/crowd_spectator_man_green_jacket_jeans_poses.jpg) | 1,166 | 243.6 KB |
| <img src="previews/crowd_spectator_old_man_blue_polo.jpg" width="240" alt="Spectator, older man in a blue polo shirt, low poly character: Older man in the crowd: blue polo shirt, brown dress pants, shoes, bald, glasses."> | **Spectator, older man in a blue polo shirt**<br>[`crowd_spectator_old_man_blue_polo.glb`](models/crowd_spectator_old_man_blue_polo.glb)<br>Older man in the crowd: blue polo shirt, brown dress pants, shoes, bald, glasses.<br>[poses](previews/crowd_spectator_old_man_blue_polo_poses.jpg) | 1,058 | 256.1 KB |
| <img src="previews/crowd_mechanic_woman_orange_overalls.jpg" width="240" alt="Mechanic, woman in orange overalls, low poly character: Woman in the crowd: orange team overalls with navy blue stripes, boots, gloves, dark ponytail."> | **Mechanic, woman in orange overalls**<br>[`crowd_mechanic_woman_orange_overalls.glb`](models/crowd_mechanic_woman_orange_overalls.glb)<br>Woman in the crowd: orange team overalls with navy blue stripes, boots, gloves, dark ponytail.<br>[poses](previews/crowd_mechanic_woman_orange_overalls_poses.jpg) | 1,226 | 263.1 KB |
| <img src="previews/crowd_worker_man_light_blue_shirt.jpg" width="240" alt="Worker, man in a light blue shirt with a rag on his shoulder, low poly character: Man in the crowd: light blue button-up shirt, brown shorts, boots, short chestnut hair, rag on his shoulder."> | **Worker, man in a light blue shirt with a rag on his shoulder**<br>[`crowd_worker_man_light_blue_shirt.glb`](models/crowd_worker_man_light_blue_shirt.glb)<br>Man in the crowd: light blue button-up shirt, brown shorts, boots, short chestnut hair, rag on his shoulder.<br>[poses](previews/crowd_worker_man_light_blue_shirt_poses.jpg) | 1,214 | 267.8 KB |
| <img src="previews/crowd_spectator_man_white_tshirt_beard.jpg" width="240" alt="Spectator, bearded man in a white T-shirt, low poly character: Man in the crowd: white T-shirt, jeans, sneakers, dark curly hair, beard."> | **Spectator, bearded man in a white T-shirt**<br>[`crowd_spectator_man_white_tshirt_beard.glb`](models/crowd_spectator_man_white_tshirt_beard.glb)<br>Man in the crowd: white T-shirt, jeans, sneakers, dark curly hair, beard.<br>[poses](previews/crowd_spectator_man_white_tshirt_beard_poses.jpg) | 1,166 | 230.7 KB |

## Skeleton

The same names and the same hierarchy in every file, so animations can be swapped between characters (and animations from other humanoid skeletons can be retargeted by mapping bone to bone):

```
Quadril (root)
├── Coluna → Peito
│            ├── Pescoco → Cabeca
│            ├── Ombro_E → Braco_E → Antebraco_E → Mao_E
│            └── Ombro_D → Braco_D → Antebraco_D → Mao_D
├── Coxa_E → Canela_E → Pe_E
└── Coxa_D → Canela_D → Pe_D
```

`_E` = the character's left (+X), `_D` = right. Quadril = hips, Coluna = spine, Peito = chest, Pescoco = neck, Cabeca = head, Ombro = clavicle, Braco = upper arm, Antebraco = forearm, Mao = hand, Coxa = thigh, Canela = shin, Pe = foot.

## Folders

- `models/<id>.glb`: the finished character, with mesh, skin, skeleton, texture and clips.
- `textures/<id>.png`: the 256×512 px texture (the same one embedded in the `.glb`).
- `previews/<id>.jpg`: front and three-quarter view; `previews/<id>_poses.jpg`: one frame of each clip.
- `catalog.json`: all the characters with name, type, description, triangles, size, height and file paths, plus the skeleton and the clips.
- `docs/`: mosaic and pose sheet.

## How to use the models

- Meters, Y axis up, the character faces +Z, the origin sits on the ground between the feet.
- Use "nearest" filtering on the texture (it already comes that way in the file) and a simple diffuse material: the main light and shadow are already painted in.
- The animations are on the skeleton: play any clip by name, in a loop. For crowds, play the same clip with different start times.

Example in JavaScript, with the glTF loader and the animation mixer of your 3D web library:

```js
const glb = await gltfLoader.loadAsync("models/mentor_zelia.glb");
scene.add(glb.scene);
const mixer = new AnimationMixer(glb.scene);
const walk = glb.animations.find((c) => c.name === "andar"); // walk
mixer.clipAction(walk).play();
// every frame: mixer.update(dt)
```

## FAQ

### What format are the characters in?

Binary glTF 2.0 (`.glb`), one file per character, with mesh, skin, skeleton, material, texture and animations embedded. The texture is also available as a loose PNG in the `textures/` folder.

### Can I import them into any game engine or 3D program?

Yes, into any engine, web library or 3D editor that reads glTF 2.0 with skinning. There are no proprietary extensions.

### Can I swap animations between characters?

Yes. All of them have the same skeleton (same names, hierarchy and rest pose), so any clip from one character plays on any other.

### Can I use them in a commercial game?

Yes. The characters are in the public domain (CC0 1.0): use, modify and redistribute them without asking for permission or giving credit. Credit is welcome (see [`CITATION.cff`](CITATION.cff)).

### Do the characters imitate real people, brands or games?

No. Names, faces, clothes and colors are made up; the overalls and clothes have no logo, brand or real company text.

### Why did the file names change?

Since December 2026 the pack has a new name and the files have English names with the role first (`mentor_zelia.glb`, `co_driver_ines.glb`, `crowd_marshal_man_orange_vest.glb`). The models are the same; `catalog.json` lists the earlier name of each file in `former_id`.

### How were they made?

By script: the body is a mesh of stitched rings (12-sided torso and head, 6-sided arms, 7-sided legs), with a UV layout designed for the face and skin weights per ring; the texture is painted by code region by region (face, clothes, pants, footwear and hair) and the animations are calculated frame by frame on the skeleton. Each file was opened again and had every clip played to check that no joint tears.

## License

Public domain ([CC0 1.0](LICENSE)): use, modify and redistribute, including in commercial projects, without asking permission or giving credit. Credit to Kayque Rotondo is welcome; citation metadata is in [`CITATION.cff`](CITATION.cff).
