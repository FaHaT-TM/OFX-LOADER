# 🫀 OFX-LOADER (working title: "the fridge inside the fridge")

> **Status:** `mostly stable` · **License:** MIT (Mentally Incapable of Tuesdays) · **Built with:** 3 % code, 41 % certitude, 56 % vape juice and one (1) wolf that ate the icon

[![Build](https://img.shields.io/badge/build-passing--ish-brightgreen)](#)
[![Coverage](https://img.shields.io/badge/coverage-emotional-yellow)](#)
[![Dependencies](https://img.shields.io/badge/dependencies-0--ish-orange)](#)
[![Vibes](https://img.shields.io/badge/vibes-immaculate-ff69b4)](#)
[![Soup](https://img.shields.io/badge/soup-ready-blue)](#)

---

## What is this?

It's a program that loads another program into its own brain and then acts like nothing happened.

Picture a Russian nesting doll, except the inner doll is a **DLL**, the outer doll is a **loader**, and between them lives a small dark database that stores *nothing* of yours except a hash of the thing you typed, because we are paranoid in a very specific, load-bearing way.

There is also a **key**. The key is not a key. The key is a *vibe* with a checksum.

> *"A loader is just a folder that learned to walk."*
> — ancient proverb, probably printed on a mug

---

## The Plot (short version)

```
You ──▶ type a key ──▶ the loader checks the key ──▶ the database gets deleted
                                                   │
                                                   ▼
             the game starts ──▶ the loader runs ──▶ a driver drives, a pipe pipes,
                                                   │   a feed feeds, an overlay overlays
                                                   ▼
                             the fridge is now inside the fridge
```

### Characters

| Name | Role | Personality |
|---|---|---|
| `loader.exe` | The protagonist | Wakes up with a random name every time, like a fugitive with a clipboard |
| `keys.db` | A locked briefcase | Dies immediately after the first successful login. Farewell, sweet temporary database |
| `license.dat` | The ghost of the briefcase | Bound to your machine, your install, and arguably your soul |
| `admin.exe` | God, but with buttons | Holds three rings: Ban, Unban, and the one we don't talk about (Reset bind) |
| `HWID` | A 64-character poem | Hashes your hardware so well it could be a verse |
| `GUID` | A 32-character sigh | Lives under `%LOCALAPPDATA%`, dreams of being an actual UUID |
| `codeword` | A cute nuke | Say it out loud and the license decides to leave the chat |
| `V1` | Fifteen files in a trench coat | Encrypted, packed, extracted, and started, all before breakfast |

---

## Installation

```bash
# 1. Clap twice
# 2. Look at the folder
# 3. It's not there, the folder is a metaphor
# 4. Real steps:
build.bat
```

If `build.bat` says something about `PkgConfig`, that's not an error, that's the build system doing **interpretive dance**. Ignore it. It respects you.

```bash
keytool.exe add --days 30
# key:       OFX-XXXX-XXXX-XXXX-XXXX
# codeword:  XXXX-XXXX   ← put this in a fireproof box next to your 2FA codes
```

Send yourself three files. Send yourself a wolf. Send yourself the whole folder. The loader will not mind; the loader is mostly dust and `bcrypt.lib` anyway.

---

## Usage, in three acts

### Act I — The Handshake (no handshake)

The tester clicks **Copy HWID + GUID**. The clipboard now contains:

```
hwid: <a 64-character hex poem>
guid: <a 32-character hex sigh>
```

They send this to you. You paste it into `admin.exe` → **New key...** in a single field. The field reads your mind: 64 chars? HWID lock. 32 chars? GUID lock. Both? Both. A plain sentence? It sighs and tells you to try again.

### Act II — The Login

```
loader.exe --key OFX-...
```

The loader says `License activated; database removed`, and the briefcase explodes into confetti. The `license.dat` is born. It is small, encrypted, and personal.

### Act III — The Load

Press **Load**. UAC asks if you're sure. Your ancestors are not. The loader:

1. decrypts a DLL that has no business being in your RAM,
2. maps it into its own process like a body snatcher with good manners,
3. unpacks the V1 folder into `%LOCALAPPDATA%\OfxV1`,
4. starts a PowerShell script which elevates itself, loads a driver into the kernel, starts a pipe, starts a feed, starts an overlay, and exits stage left.

Then, in game: **INSERT** opens a menu, **END** leaves, **F10** turns the radar into a bedtime story.

---

## The technical bit (surgically abstracted)

AES-256-GCM is used, because we are polite criminals. HMAC-SHA256 watches the exe's every move like a disappointed dad. The monitor thread checks the licence every **5 seconds**, which is exactly the interval at which loyalty can be bought.

The V1 folder is packed and **encrypted inside the loader**. So the loader weighs about 2.6 MB and contains:

- a DLL,
- a driver,
- a tiny admin panel,
- several PowerShell scripts,
- and a piece of the soul of everyone who ever typed `ReadProcessMemory` at 3 a.m.

`admin.exe` is the same ImGui/DX11 aesthetic as the loader because *a consistent visual style is a love language*.

---

## FAQ

**Q: The game must be started before the loader?**  
**A:** Yes. The loader loads the loading of things; it does not play the game for you. Start the game, then run the loader, then press Load, then pretend the fps was fine.

**Q: Where did `keys.db` go?**  
**A:** It was consumed on first login like a chocolate bar in a Tsarist court. It left a `license.dat` behind. That's the briefcase's ghost. Do not pet it.

**Q: What does "Reset bind" do?**  
**A:** It clears the HWID and GUID lock from a key, freeing it to love again. It's the "moving on" button in a relationship between a license and a motherboard.

**Q: I forgot my key.**  
**A:** The database stores only the SHA-256 of it. We don't have it either. We are all equal in the eyes of the hash.

**Q: Is this a virus?**  
**A:** It's a *you* program, and it is encrypted. It's as many viruses as a fridge can hold, which is to say: the quantity of virus in your fridge is not the point. The point is the fridge.

**Q: It doesn't work.**  
**A:** Turn it off and on again, but emotionally.

**Q: Why a wolf?**  
**A:** The wolf ate the old `new.ico` and became `icon.ico`. It's the project's only honest employee. It appears at 16 to 256 pixels and has stopped answering questions.

---

## Architecture (a poem)

```
.───.      .───.      .───.      .───.
│ c │──────│ h │──────│ a │──────│ o │
│ r │  ┌───│ w │  ┌───│ d │  ┌───│ s │
└─┬─┘  │   └─┬─┘  │   └─┬─┘  │   └─┬─┘
  │    │     │    │     │    │     │
  ▼    ▼     ▼    ▼     ▼    ▼     ▼
why it  hwid  guid  who   how   where  💀
```

The diagram is load-bearing. Do not delete it. The build will still work, but the README will fall over.

---

## Project layout

```
loader/
  build.bat        ← the ritual
  src/             ← the content
  tools/           ← the spanner
  ui/              ← the vibe supply (Dear ImGui + FreeType, vendored, sorry for the size)
  README.md        ← the README you are not reading because you are reading this one
```

---

## Roadmap

- [x] Make a loader
- [x] Make it one folder
- [x] Encrypt the fridge inside a bigger fridge
- [x] Give it a pretty face
- [x] Give the pretty face a wolf
- [ ] Make the wolf run at 60 fps
- [ ] Explain the project in a sentence without saying "basically"
- [ ] Rename `loader_cli.exe` to `loader_shy.exe`
- [ ] Replace all error messages with haikus (see below)

```
access denied: no
the key says hello to nobody
did you try nothing
```

---

## Contributing

Pull requests are welcome. Please ensure that:

1. Your commit message is either one word (`fix`) or a short story.
2. You have not added a dependency in six different ways.
3. If you must add a dependency, it should be FreeType. It's already here. It lives in the walls now.
4. Your code compiles, or looks like it compiles from a distance.

---

## Credits

- **Dear ImGui** — the agent of UI
- **FreeType** — the typographer in the basement
- **Verdana** — the font that says "we're getting away with it"
- **The wolf** — the icon
- **You** — the reason the `keys.db` had a purpose

> *"Everything is a loader if you believe hard enough."*
> — André Breton, in a parallel universe where he fixed a game overlay

---

<p align="center"><sub>README generated by 100% pure abstraction. Any resemblance to real architecture is a coincidence you made up.</sub></p>
<p align="center"><sub>If you are reading this in a computer science class, please close the tab and go back to studying. If you are reading this in a fridge, this project is already inside you.</sub></p>
