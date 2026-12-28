# Sunset Padel

A cartoon 3D padel game that runs in the browser. Made for PC with a keyboard, and it also has touch controls.

**Play:** https://malcolmjusuf.github.io/sunset-padel/

- Story mode with 8 chapters, tournament mode, and quick matches
- 11 characters and 10 rackets, each with its own stats and skill
- Hold and release to charge a shot, jump smash in first person, trick shots, first and second serve
- Online rooms for up to 4 players: pick a team, fill empty seats with bots
- Practice mode for 8 shots, with timing rings that fade as you improve
- Chase smashes that bounce out over the fence, through the door
- Daily challenges with outfit and racket color rewards, replays, and match stats
- Voiced characters, a commentator, and a live crowd

## Controls

| Key | Action |
| --- | --- |
| WASD | Run and aim |
| J / K / L | Smash or volley / lob or bandeja / drop or slice (hold, then release) |
| Space | Jump |
| Shift | Dash |
| E | Skill |
| 1 to 4 | Emotes |
| M / V / P | Music / voices / pause |

## Run it locally

Serve the folder, for example `python3 -m http.server`, then open the address it prints.

## Credits

3D by [Three.js](https://threejs.org) (MIT). Voices generated with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) (Apache 2.0).

## Play with a friend

Choose Online, create a room, and send the code or the invite link. Be partners against bots, or face each other. The two browsers connect directly (WebRTC through PeerJS), so there is no game server. Some networks block direct connections; a different Wi-Fi or a phone hotspot usually helps.
