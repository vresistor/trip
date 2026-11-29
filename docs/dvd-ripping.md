# DVD ripping: a built-in reader, with libdvdcss and MakeMKV as steps the user takes

28 November 2026, revised 29 November 2026. Proposed; nothing here is built yet.

**What the owner asked for:**
- DVDs rip with a reader built into Trip.
- MakeMKV is kept for Blu-ray, where it's the only real option.
- MakeMKV's setup belongs on the Video disc tile, not in an app setting.
- There's no separate DVD and Blu-ray option unless one turns out to be needed.
- Nothing on the user's computer is run without their OK.
- It all works on Windows, macOS and Linux.

**Decided by the owner, 29 November 2026: Trip ships nothing that decrypts.**
This reverses the decision of 28 November to bundle libdvdcss.
- No package of Trip contains libdvdcss, and MakeMKV is never bundled.
- **Each is a step the user takes, explained in the app:**
  - libdvdcss, for encrypted DVDs;
  - MakeMKV, for Blu-ray, or for DVDs if the user prefers it.
- Unencrypted DVDs rip with nothing extra.
- The bundled ffmpeg (BtbN's, which has libdvdcss linked in, 0.1) is replaced by an ffmpeg this project builds. It has libdvdread and libdvdnav but no libdvdcss. libdvdread loads libdvdcss at run time if the user has installed it (2.3).
- CI already refuses to publish a bundle whose ffmpeg carries libdvdcss's messages: `.github/workflows/build.yml`, step "Check the bundle can't decrypt DVDs". The 68 earlier CI bundles were deleted. No release was ever made.

Section 2 sets out what the decision means, and answers the owner's question:
**how easy is it for a person to install libdvdcss?** (2.6 to 2.10). Section 5.4 holds
the exact wording for the tile.

This builds on `cross-platform.md` (MakeMKV in §5, signing in §6.1) and
`portability.md` (§5, "is there an open alternative?"). It doesn't repeat them.

Marks used here, as in those two docs:
- *(ran)* means checked by running it, on 28 or 29 November 2026;
- *(read)* means read in the source or the page linked, on the same days;
- **to find out** means not known yet, and the phase that needs it says so.

---

## 0. What running things showed first

These findings change the starting point. Three of them correct what earlier docs and notes said.

**0.1 The flatpak's bundled ffmpeg had libdvdcss inside it.**
- The bundled ffmpeg (BtbN `autobuild-2026-10-31`, `N-128227-g4811625b5f`) contains libdvdcss's own messages: "cracking title key at block %i", "failed to crack the disc key", "Error cracking CSS key" *(ran: `strings`)*.
- Run on a test image with `DVDCSS_VERBOSE=2`, it prints `libdvdcss debug: … cracking title key at block 318 … unencrypted title` *(ran)*. So the code isn't only present; it runs.
- **Why:** BtbN's GPL builds compile libdvdcss as a static library and build libdvdread with `-Dlibdvdcss=enabled`, for every non-LGPL variant on Linux and Windows. See [`scripts.d/50-dvd/30-libdvdcss.sh`](https://github.com/BtbN/FFmpeg-Builds/blob/242c59f7f0/scripts.d/50-dvd/30-libdvdcss.sh) and [`40-libdvdread.sh`](https://github.com/BtbN/FFmpeg-Builds/blob/242c59f7f0/scripts.d/50-dvd/40-libdvdread.sh). (Pinned to 242c59f7f0, the last commit that touched them.) They were added together in commit [7e6ac5adfa](https://github.com/BtbN/FFmpeg-Builds/commit/7e6ac5adfa19bd64e25bfb15a13a440f2390e38f), 3 March 2024 *(read)*.
- **Why nobody noticed:**
  - `ldd` shows no libdvdcss because it's linked in.
  - CI's old check matched file names (`find … -iname '*dvdcss*'`), and a static library has no file of its own.
- **What was done, 29 November:**
  - CI now looks for libdvdcss's messages in the binary. While they're there, it builds the bundle but doesn't upload it.
  - The 68 CI bundles uploaded before that were deleted.
  - `THIRD-PARTY.md` says what the old bundle held.
  - No release was made.
- **What's left** is phase D0: replace the ffmpeg (2.3).

**0.2 libdvdread and libdvdnav aren't in the GNOME 50 runtime. They're on the host.**
- Inside the flatpak, `find / -iname 'libdvd*'` turns up nothing under the runtime's `/usr`. The `org.gnome.Platform//50` and `org.gnome.Sdk//50` images have neither library *(ran)*.
- What can be seen is the host's: Fedora 44's `libdvdread-7.0.1` and `libdvdnav-7.0.0` (`libdvdread.so.8`, `libdvdnav.so.4`), at `/run/host/usr/lib64` *(ran: `rpm -q`, and `ls` inside the sandbox)*.
- The earlier note that the runtime ships them was looking at the host.

**0.3 The two ffmpegs differ.**
- The runtime's `/usr/bin/ffmpeg` is 7.1.3 and has no `dvdvideo` demuxer *(ran: `-demuxers`)*.
- The ffmpeg Trip actually runs is the bundled one in `/app/bin`. It has `dvdvideo` and the `bluray` protocol *(ran)*. This matches `portability.md` §5.
- The bundled ffmpeg is dynamically linked against glibc (`file /app/bin/ffmpeg`: "dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2") *(ran)*. That matters, because a fully static binary can't load a library at run time. Our own build must stay dynamic too (2.3).

**0.4 The sandbox can load a libdvdcss from outside it** *(ran, 29 November; details in 2.7)*.
- With `--filesystem=host`, the host's `/usr` is at `/run/host/usr`.
- libdvdcss builds from RPM Fusion (1.5.0), Arch (1.6.0) and Homebrew on Linux (1.6.0) all loaded inside the Trip flatpak, against the runtime's glibc 2.42.
- The host's own libdvdread, loaded from `/run/host/usr/lib64`, found libdvdcss and handed it the test image.

**0.5 The built-in path already works end to end on an unencrypted image.**
- An ISO made with `dvdauthor` held one title with two audio languages, a subtitle track and three chapters, plus a second title set with two more titles.
- The bundled ffmpeg remuxed title 1 to MKV with `-f dvdvideo -title 1 -map 0 -c copy` *(ran)*. It kept:
  - MPEG-2 video;
  - AC-3 audio tagged `eng` and `fre`;
  - `dvd_subtitle` tagged `ger`, carrying a 136-byte header that starts `palette: fefefe, 000000, …` (the disc's colours);
  - all three chapters at 0:00, 0:30 and 1:00.
- Titles 2 and 3 probed at 20 s and 90 s, and title 4 gave "Stream not found" *(ran)*.
- **What this doesn't show:** encryption, real authoring, or bad sectors. Those need real discs (section 7).
- None of this needs libdvdcss. **Unencrypted DVDs rip with nothing extra.**

**0.6 libdvdcss writes a key cache to `~/.dvdcss` on the host** *(ran: the test run created one)*. That's because the flatpak sees the host's home. When the user's libdvdcss is in use, Trip points `DVDCSS_CACHE` at its own cache folder (2.5).

---

## 1. Reading DVDs without MakeMKV

### 1.1 The options

| Option | What it is | For | Against |
|---|---|---|---|
| **A. ffmpeg's `dvdvideo` demuxer** | ffmpeg 7.0+ reads a DVD title through libdvdnav (playback) and libdvdread (structure) *([ffmpeg-formats](https://ffmpeg.org/ffmpeg-formats.html#dvdvideo), read)* | Already bundled and proven here (0.5). Output is MKV with no re-encode. Languages, flags, palette and chapters come for free. One more way of running a tool Trip already runs | It can't list titles: it opens one title by number, and "Defaulting to title #1 … validation suggested" if none is given ([dvdvideodec.c](https://github.com/FFmpeg/FFmpeg/blob/67240ca40f83da4a0160cce250bebb6adae4955c/libavformat/dvdvideodec.c), read). On a read error it stops: "Unable to read next block of PGC". It has no retry |
| **B. libdvdread / libdvdnav in-process, through Rust FFI** | Trip links the two C libraries and reads the disc's structure (IFO) itself | The only way to list titles, cells, title sets and stream attributes the way HandBrake and VLC do. libdvdnav can also run the disc's own first-play program (1.4) | There's no crate worth depending on (1.2), so it means writing a small binding. More C to build per OS |
| **C. Copy the files, then remux** (`dvdbackup`-style) | Copy the VOBs to disk, then run A on the copy | One pass over the disc. Retries and a sector map, as for CDs. ffmpeg's own docs recommend a hard-drive copy for `-preindex` | Needs 4.7–8.5 GB of scratch space per disc. A whole-disc copy also reads the bad sectors that ARccOS and RipGuard plant (section 4) |

**Recommendation: B for the scan, A for the rip, and C only if real discs show it's needed.**
- **Video disc** lists titles in-process with libdvdread (B).
- **Rip** runs the bundled ffmpeg with `-f dvdvideo -title N` straight from the drive (A).
- C is held back as the fallback for discs that won't read straight through. It copies only the chosen title's cells, so it never touches the planted bad sectors (section 4).
- All three read encrypted discs only when the user's libdvdcss is found (2.3).

### 1.2 Rust crates *(read: crates.io and each repository)*

| Crate | What | Verdict |
|---|---|---|
| [`dvdread-rs`](https://github.com/theflanman/dvdread-rs) 0.2.0 | bindgen against the system libdvdread. GPL-3.0, one star, last pushed December 2024 | Too thin and unmaintained to depend on. Its approach (bindgen on `dvdread/ifo_read.h`) is the one to copy |
| [`oxideav-dvd`](https://github.com/OxideAV/oxideav-dvd) 0.0.5 | Pure Rust ISO 9660 + UDF + IFO parsing (titles, PGCs, cells, colour table, stream attributes). MIT. "No CSS yet" | Interesting, but 0.0.x with one star. Not for now |
| [`libfreemkv`](https://github.com/freemkv/libfreemkv) | Rust drive access with CSS, and AACS with keys you supply. The GitHub README says MIT and "consumed by git tag", but crates.io has a `libfreemkv` 1.1.0 under AGPL-3.0-only. The two don't agree, and it isn't clear they're the same project | It decrypts, so it's ruled out by the decision anyway |
| [`dvdcss`](https://crates.io/crates/dvdcss) 0.1.2 | Bindings to libdvdcss, from 2021 | Not needed: libdvdread loads libdvdcss itself |

**Plan:** a small `dvd-sys` module in `crates/steps`, as `libchdman-rs` builds MAME's C.
- Its `build.rs` compiles **libdvdread and libdvdnav only**, from pinned VideoLAN tarballs, checked against their published SHA-256.
- libdvdread is configured with `-Dlibdvdcss=disabled`. Its meson option is "Link directly against libdvdcss", and if it isn't found or is disabled, "libdvdcss is loaded dynamically" *(read: libdvdread 7.1.1 `meson_options.txt` and `meson.build`)*. With `auto`, a build machine that happened to have libdvdcss would link it in. So it must be `disabled`, never `auto`.
- Bindings cover only what the scan uses: `DVDOpen`, `ifoOpen`, the title table (`tt_srpt`), each PGC's cells and playback time, the audio and subpicture attributes, and libdvdnav's VM for first-play.
- **Licences:** both are GPL-2.0-or-later, compatible with Trip's GPL-3.0-or-later.

### 1.3 What the MKV should hold, compared with MakeMKV

| | MakeMKV | ffmpeg `dvdvideo` → MKV | Gap |
|---|---|---|---|
| Video | MPEG-2 as on the disc | Same *(ran)* | — |
| Audio | Every track, language, commentary flag | Every track, language. Commentary, visually-impaired and karaoke are set from the IFO's code extension *(read: `dvdvideodec.c` sets `AV_DISPOSITION_COMMENT` etc.)* | Track names ("Director's commentary") aren't on a DVD; MakeMKV makes them up from the flags. Trip can do the same in a metadata pass |
| Subtitles | `dvd_subtitle`, palette and size, forced flag | `dvd_subtitle`, palette *(ran)*, forced flag from code extension 9 *(read)*, `VIEWPORT` (widescreen, letterbox, pan and scan) | No `size:` line in the header. Players default to 720×480/576, so probably harmless (**to find out** with Jellyfin and mpv) |
| Chapters | Yes | Yes, from the IFO *(ran)*. `-preindex` makes them exact but reads the title twice | Without `-preindex`, chapter times come from the IFO's cell times. Usually right to the frame; worth checking against MakeMKV on one real disc |
| Angles | Chosen angle | `-angle N` | Rare. Angle 1 by default |
| Title, duration tags | Yes | The MKV muxer writes `DURATION` per stream | `check_whole` (`makemkv.rs`) already reads exactly that |

Nothing is re-encoded. **Smaller video** (Transcode) and **Original video** (Remux) carry on as now.

### 1.4 How HandBrake and VLC do it

- **HandBrake** reads DVDs in-process with libdvdread and libdvdnav (`libhb/dvdnav.c`). It doesn't ship libdvdcss (2.1).
  - Its scan drops titles with "bogus cell addresses", titles too short or too long, and duplicate audio tracks *(read: [dvdnav.c at a1047ae](https://github.com/HandBrake/HandBrake/blob/a1047ae557f58fdb43f5836f29deb6219b3c861c/libhb/dvdnav.c))*.
  - Picking the main feature is in 3.1.
- **VLC** plays through libdvdnav with libdvdcss linked in. Flathub's VLC builds libdvdread 7.1.1, libdvdnav 7.0.0 and libdvdcss 1.6.0 from download.videolan.org as modules, with SHA-256 checksums ([manifest at a0f425f](https://github.com/flathub/org.videolan.VLC/blob/a0f425f6a9a8f2d11735cf6abf10c64821a50ea2/org.videolan.VLC.yaml), read).
- **Trip's split** follows HandBrake for listing and choosing, and leaves the stream copy to ffmpeg, which VLC and HandBrake both use underneath.
- **And like HandBrake, Trip leaves decryption to a library the user installs.**

---

## 2. CSS decryption: libdvdcss is the user's step

### 2.1 What others do

| Project | Ships libdvdcss? | Source |
|---|---|---|
| VLC (Flathub, Windows, macOS) | Yes, linked in | Flathub manifest above *(read)*. VLC 3.0.24 for Windows has no separate libdvdcss file: `libdvdread_plugin.dll` and `libdvdnav_plugin.dll` each carry libdvdcss's own messages ("cracking title key", "Error cracking CSS key") *(ran: `7z l` and `strings` on `vlc-3.0.24-win64.7z`)*. VideoLAN says libdvdcss "can find and guess keys from a DVD", and that a 2008 Conseil d'État decision on interoperability authorises it in France, "the only one [law] to be applicable to VideoLAN", which "is NOT a US-based organization" ([videolan.org/legal](https://www.videolan.org/legal.html), read) |
| HandBrake | **No, since 22 March 2008** | Commit [ecc54675dd](https://github.com/HandBrake/HandBrake/commit/ecc54675dddb56825215ce0c11358f81fc72f660) (svn r1354): "Banishes libdvdcss, removing DVD decryption from HandBrake's binaries". The Mac build then loaded VLC's copy if present *(read)*. Its docs today: "HandBrake also does not defeat or circumvent copy protection of any kind", and they point to MakeMKV instead ([about.markdown](https://github.com/HandBrake/handbrake-docs/blob/master/source/docs/en/latest/introduction/about.markdown), read). Its Flathub manifest has no libdvdcss, but declares an add-on slot, `fr.handbrake.ghb.Plugin`, that's never downloaded unless asked for (`"no-autodownload": true`) ([fr.handbrake.ghb at 7b5d323](https://github.com/flathub/fr.handbrake.ghb/blob/7b5d323dd037d69089b5dea5eb4bb78334b5d181/fr.handbrake.ghb.json), read). The add-on that fills it is 2.7's |
| Totem, Clapper, mpv, Kodi, Kaffeine and others on Flathub | Yes | A code search of the `flathub` organisation for "libdvdcss" finds it in each of their manifests *(ran: GitHub code search, 29 November)*. Totem builds it into a codecs extension that's bundled with the app |
| BtbN's ffmpeg builds | Yes, statically, since March 2024 | 0.1 *(read)* |
| ffmpeg itself | No. Its docs say the demuxer "does NOT have decryption code of any kind" | ffmpeg-formats *(read)* |

### 2.2 What the law says, plainly

**UK, CDPA 1988 s.296ZB** ([legislation.gov.uk](https://www.legislation.gov.uk/ukpga/1988/48/section/296ZB), read):
- It's a crime to deal in a device "primarily designed, produced, or adapted for the purpose of enabling or facilitating the circumvention of effective technological measures". Dealing means making it for sale, importing it (other than for private use), or selling, offering or distributing it in the course of a business.
- It's also a crime to distribute such a device "otherwise than in the course of a business to such an extent as to affect prejudicially the copyright owner".
- Penalties run to two years' prison on indictment.

**UK, CDPA s.296ZD, the civil side** ([legislation.gov.uk](https://www.legislation.gov.uk/ukpga/1988/48/section/296ZD), read):
- Whoever "manufactures, imports, distributes, sells or lets for hire" a device "primarily designed … for the purpose of enabling or facilitating the circumvention" can be sued. That includes the film's copyright owner, whoever issues it to the public, and the owner of the protection itself.
- **Here "distributes" needs no business and no harm to the copyright owner.** So the civil route reaches a free download plainly.

**US, 17 U.S.C. §1201(a)(2)** ([Cornell LII](https://www.law.cornell.edu/uscode/text/17/1201), read):
- No one may "offer to the public, provide, or otherwise traffic in" technology "primarily designed or produced for the purpose of circumventing" an access control. "Circumvent" includes "to descramble a scrambled work".
- **No commercial purpose is needed for civil liability.** The crime in §1204 needs the act to be "willfully and for purposes of commercial advantage or private financial gain" ([§1204](https://www.law.cornell.edu/uscode/text/17/1204), read).
- **Precedent:**
  - In *Universal City Studios v. Corley* (2d Cir. 2001), 2600.com was barred from posting DeCSS **and from linking to it**.
  - 321 Studios was barred from selling DVD X Copy in 2004 and shut down.
  - ([Corley](https://en.wikipedia.org/wiki/Universal_City_Studios,_Inc._v._Corley), [321 Studios](https://en.wikipedia.org/wiki/321_Studios), read: summaries, not the judgments.)
- **The realistic risk is a takedown, not a prosecution.** GitHub accepts §1201 claims through a form that must describe the measure and "how the accused project is designed to circumvent" it ([GitHub guide](https://docs.github.com/en/site-policy/content-removal-policies/guide-to-submitting-a-dmca-takedown-notice), read).

**Why the distributor carries the risk.** Every one of these rules is aimed at whoever
makes, offers, provides or distributes the decrypting thing. In each, the device test is about the library: Trip as a whole
isn't "primarily designed" to get round CSS, but libdvdcss is. So a Trip
download with libdvdcss inside it would make the project a distributor of a
circumvention device. It would be doing what VLC does, but without VideoLAN's French-law
footing, and under a pseudonym rather than as an organisation. That is the
exposure the owner has chosen not to carry.

**Why the user installing it themselves is the line.**
- Trip's downloads and source then contain nothing that decrypts. Nothing in them is "primarily designed" to get round CSS.
- The user gets libdvdcss from VideoLAN, from their distribution or from Homebrew. Each of those distributes it under its own judgement, as it does now for VLC and others.
- Whether *using* libdvdcss on a disc you own is lawful where you live is the user's own question. The circumvention act itself is theirs. `THIRD-PARTY.md`'s "Your own use" already says: discs you own, and know your own law.
- HandBrake has drawn the same line since 2008 (2.1).

**What keeps the remaining exposure small:**
1. **Ship nothing that decrypts.** CI enforces it (2.4).
2. **Don't market decryption.** Trip's own words say "reads DVDs" and "encrypted DVDs need libdvdcss", never "removes copy protection" or "rips protected discs". (§1201(a)(2)(C) is about marketing.)
3. **Be careful with links.** *Corley* barred linking to DeCSS when it was done knowingly to spread it. So the tile links to the *distributor's* own page or package (VideoLAN's libdvdcss page, RPM Fusion's how-to, Homebrew's formula page, MSYS2's package page), never to a file Trip hosts or mirrors. Whether even those links are a risk is decision D-4.
4. **Keep the reasons honest.** The tile says *why* Trip doesn't come with it, in one line (5.4).

### 2.3 Our own ffmpeg, without libdvdcss

| | Linux flatpak (GitHub Releases) | Flathub | Windows | macOS |
|---|---|---|---|---|
| ffmpeg | Built by this project: ffmpeg with `--enable-libdvdread --enable-libdvdnav`, and libdvdread built with `-Dlibdvdcss=disabled` (1.2). Dynamically linked against the runtime's glibc, so it can load a library at run time (0.3). A flatpak manifest module, as Flathub's VLC builds it, minus libdvdcss | The same modules. Flathub builds from source and allows no binaries in a submission ([requirements](https://docs.flathub.org/docs/for-app-authors/requirements), read), so this was needed for Flathub anyway | The same configuration, cross-built (cross-platform §4.1). libdvdread loads `libdvdcss-2.dll` (2.8). BtbN's `win64-gpl` can't be used: the same scripts link libdvdcss in for `win*` targets *(read)* | The same configuration (cross-platform §4.1). libdvdread loads `libdvdcss.2.dylib` (2.9) |
| Trip's own scan (`dvd-sys`, 1.2) | libdvdread and libdvdnav, static, `-Dlibdvdcss=disabled` | The same, as a module | The same | The same |

**What libdvdread looks for** *(read: libdvdread 7.1.1 `src/dvd_input.c`, the same in 7.0.1)*:
- the file name `libdvdcss.so.2` on Linux, `libdvdcss-2.dll` on Windows, `libdvdcss.2.dylib` on macOS;
- found by the system's normal search (`dlopen(CSS_LIB, RTLD_LAZY)`, or `LoadLibraryExA` on Windows), with no environment variable of its own;
- looked up again on every `DVDOpen`, so *Check again* works without restarting Trip;
- if it isn't found, it logs "Encrypted DVD support unavailable." as a warning and reads the disc without it. ffmpeg's `dvdvideo` passes libdvdread's warnings on as `libdvdread: …` at warning level *(read: `dvdvideodec.c`, `dvdvideo_libdvdread_log`)*.

**How Trip points it at the user's copy, per OS.** Trip finds the file itself (2.7 to 2.9), then:
- **in its own process** (the scan): loads that file by its full path first. A later load by the bare name then gets the copy already loaded. On Linux that held in the sandbox *(ran: a load by full path, then `libdvdcss.so.2` by name, both succeeded)*. Windows does the same by design: the loader checks "whether a DLL with the same module name is already loaded into memory (no matter which folder it was loaded from)" ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order), read). On macOS it's **to find out**.
- **for ffmpeg**, which is a separate process, see each OS's section.

**Licence obligations** drop: Trip no longer carries libdvdcss's source or licence.
libdvdread and libdvdnav stay in `PROVENANCE.txt` and `licenses/` as before.

### 2.4 The CI rule

- **Now** (29 November): the bundle isn't uploaded while `strings target/flatpak/tools/ffmpeg` contains "Error cracking CSS key".
- **Once our own ffmpeg lands, make it a failure, and wider:**
  1. **No libdvdcss anywhere:** fail if any file in any bundle (the flatpak, and later the Windows and macOS archives) matches `*dvdcss*` by name, or contains "Error cracking CSS key", "cracking title key" or "failed to crack the disc key".
  2. **No MakeMKV anywhere:** `*makemkv*`, `*libmmbd*`, and `strings` for `makemkvcon` / `libmmbd` / `GuinpinSoft`.
  3. **It still reads DVDs:** ffmpeg lists the `dvdvideo` demuxer, and rips the CI test ISO (section 7).
  4. **It looks for libdvdcss:** with the user's libdvdcss absent, ffmpeg's log on the test ISO contains "Encrypted DVD support unavailable." That proves libdvdread was built to load it, not to do without it.
- `THIRD-PARTY.md` then says the bundle contains no libdvdcss, and why.

### 2.5 Small things the user's libdvdcss brings

- **Key cache.** Trip sets `DVDCSS_CACHE` to `<cache>/trip/dvdcss` for ffmpeg and for itself. Otherwise libdvdcss writes `~/.dvdcss` on the host (0.6), or a folder under `CSIDL_APPDATA` on Windows *(read: `libdvdcss.c` calls `SHGetFolderPathA` with it; the exact folder name wasn't read)*. Working files then stay in one place, which the Working files page already shows.
- **Logging.** `DVDCSS_VERBOSE=1` while Trip reads, so the run record says when a title key couldn't be found. The run record also names the libdvdcss Trip used: its path and version.
- **What the user sees when a key can't be found.** There are two cases *(read: libdvdcss 1.6.0 `css.c` and `libdvdcss.c`)*:
  - **The key search fails outright.** libdvdcss logs "fatal error in Video Title Set (VTS) Content Scrambling System (CSS) key", and `dvdcss_seek` returns -1, so the read fails. ffmpeg then stops with a read error, which Rip already reports.
  - **libdvdcss decides the title isn't scrambled.** It logs "unencrypted title" and uses a zero key, as in 0.5. If it decided that wrongly from the blocks it sampled, the sectors pass through still scrambled, and ffmpeg writes noise. The whole-title check passes because the length is right. Whether this happens on real discs is **to find out**.
  - For the second case, the Rip step also checks that the picture decodes:
    - decode a few seconds at three points with ffmpeg;
    - count decode errors;
    - fail the title with *"The picture didn't come out right. libdvdcss couldn't read this disc's keys."*
  - **To find out** on a real disc: what scrambled MPEG-2 actually looks like to ffmpeg's decoder.

**How Trip knows the disc is encrypted** (needed before the tile can ask; not designed in detail yet):
- **From the drive:** a DVD drive reports whether a disc uses CSS. That's the copyright information in READ DVD STRUCTURE, format 01h, the same question libdvdcss asks in `ioctl_ReadCopyright`. It's a status read, not decryption. Trip already sends its own SCSI reads on Linux (`media.rs`). **To find out:** the same on Windows (`IOCTL_SCSI_PASS_THROUGH`) and macOS, and how a USB drive answers.
- **From the sectors:** a scrambled sector has its PES scrambling bits set. libdvdcss looks at the same thing to decide "unencrypted title". This works for a disc image too.
- **The fallback:** ffmpeg's log says "Encrypted DVD support unavailable.", and then the picture check fails. That only tells Trip that libdvdcss is missing, after a wasted read, not that the disc needed it. So it's a fallback, not the way in.

### 2.6 How easy is it to install libdvdcss? The short answer

| Where | How | Ease | Verified |
|---|---|---|---|
| **Arch** | `sudo pacman -S libdvdcss`, from the main `extra` repo (1.6.0) | One command | *(ran: in an `archlinux` container)* |
| **Fedora** | Turn on RPM Fusion and its "tainted" repo, then `dnf install libdvdcss` (1.5.0) | Three commands, once | *(ran: in a `fedora:44` container)* |
| **Fedora Atomic with Homebrew** (Bluefin, Aurora) | `brew install libdvdcss` (1.6.0). No root and no restart | One command | Bottle fetched and loaded in the sandbox *(ran)*; not installed |
| **Fedora Atomic without Homebrew** (Silverblue, Kinoite) | RPM Fusion through `rpm-ostree`, with restarts | Several steps and restarts | **Not run** |
| **Debian, Ubuntu** | `apt install libdvd-pkg`, then `dpkg-reconfigure libdvd-pkg`, which downloads VideoLAN's source and builds it there (1.4.3). It needs `contrib` (Debian) or `multiverse` (Ubuntu) turned on | Two or three commands, and a question to answer | *(ran: `debian:trixie` and `ubuntu:24.04` containers)* |
| **Windows** | No current download from VideoLAN. The last DLLs are 1.2.12, from January 2012. MSYS2 has 1.6.0, inside a package archive | Hard: find a file, unpack it, put it in place | Files fetched and inspected *(ran)*; **never run on Windows** |
| **macOS** | `brew install libdvdcss` (1.6.0, Apple Silicon and Intel). VideoLAN's last `.pkg` is 1.4.2, from 2019, Intel only | One command if Homebrew is there. Then Trip has to find it (2.9) | Formula read *(read)*; **never run on a Mac** |

Sections 2.7 to 2.10 have the detail.

### 2.7 Linux, and the flatpak sandbox

**Fedora** ([RPM Fusion: Multimedia](https://rpmfusion.org/Howto/Multimedia), read: "to install libdvdcss you need enable tainted repos"; [Configuration](https://rpmfusion.org/Configuration), read):

```
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
sudo dnf install rpmfusion-free-release-tainted
sudo dnf install libdvdcss
```

- *(ran, in `fedora:44`)*: this installed `libdvdcss-1.5.0-2.fc44` from `rpmfusion-free-tainted`, as `/usr/lib64/libdvdcss.so.2`.
- RPM Fusion says the tainted repo "is dedicated for FLOSS packages where some usages might be restricted in some countries" *(read)*.
- The first line is only needed if RPM Fusion isn't on yet. Trip can tell by looking for `/etc/yum.repos.d/rpmfusion-free.repo`, which the sandbox sees as `/run/host/etc/yum.repos.d/…`. It then shows only the lines still needed.

**Fedora Atomic** (Silverblue, Kinoite, and the Universal Blue images Bluefin, Aurora and Bazzite):
- **With Homebrew** (Bluefin and Aurora come with it): `brew install libdvdcss`.
  - Homebrew's formula has an `x86_64_linux` and an `arm64_linux` bottle ([formulae.brew.sh](https://formulae.brew.sh/formula/libdvdcss), read via its JSON API).
  - *(ran)*: the bottle, fetched with `brew fetch` but not installed, needs only `libc.so.6` up to `GLIBC_2.33`, and loaded in the sandbox (below).
  - It lands in `/home/linuxbrew/.linuxbrew/lib/`, which the flatpak can see with `--filesystem=host` *(ran: `ls` inside the sandbox)*.
  - This is the easiest route on these systems: no root, no restart, nothing layered onto the OS.
- **Without Homebrew:** layer RPM Fusion with `rpm-ostree`. A plausible sequence, **not run here**:

  ```
  sudo rpm-ostree install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
  (restart)
  sudo rpm-ostree install rpmfusion-free-release-tainted
  (restart)
  sudo rpm-ostree install libdvdcss
  (restart)
  ```

  - `rpm-ostree install --enablerepo` "is only supported in a container build" *(ran: `rpm-ostree install --help`)*, so the repo can't be switched on for one command.
  - **To find out:** whether `--apply-live` saves the restarts, and the exact steps on a clean Silverblue.
  - Universal Blue images ship negativo17's `fedora-multimedia` repo, switched off, and it has `libdvdcss-1.6.0-1.fc44` *(ran: `dnf repoquery` against that repo file in a container)*. Mixing RPM Fusion into those images may clash with it (**to find out**). Homebrew avoids the question, so the tile shows only the Homebrew command there.

**Debian and Ubuntu** ([libdvd-pkg in Debian](https://packages.debian.org/trixie/libdvd-pkg), [in Ubuntu](https://packages.ubuntu.com/noble/libdvd-pkg)):

```
sudo apt install libdvd-pkg
sudo dpkg-reconfigure libdvd-pkg
```

- `libdvd-pkg` contains no libdvdcss. On `dpkg-reconfigure`, it downloads `libdvdcss-1.4.3.tar.bz2` from download.videolan.org, checks it, builds `libdvdcss2` there and installs it *(ran, in `debian:trixie` and `ubuntu:24.04`: "Downloading orig source… Checking orig.tar integrity… OK… Building the package… Installing…")*.
- The first command alone isn't enough. Its own message says "Building and installation of package(s) [libdvdcss2 libdvdcss-dev] postponed till after next APT operation", and suggests `sudo dpkg-reconfigure libdvd-pkg` *(ran)*.
- It asks whether to rebuild automatically on upgrades. Either answer works.
- It needs `contrib` on Debian, and `multiverse` on Ubuntu (`sudo add-apt-repository multiverse` first, if it's off) *(ran: the container needed both)*.
- The result is `/usr/lib/x86_64-linux-gnu/libdvdcss.so.2`, version 1.4.3, from 2021 *(ran)*. That's older than Arch's or Homebrew's 1.6.0. libdvdread only needs `dvdcss_open`, `_close`, `_seek` and `_read` (plus `_open_stream` if present), so it works with it.
- Mint, Pop!_OS and other Ubuntu-based systems have the same package (**not checked** one by one).

**Arch** ([archlinux.org](https://archlinux.org/packages/extra/x86_64/libdvdcss/)):

```
sudo pacman -S libdvdcss
```

*(ran, in `archlinux:latest`)*: `extra/libdvdcss 1.6.0-1`, as `/usr/lib/libdvdcss.so.2`.

**Other systems:** openSUSE has `libdvdcss2` in third-party repos, Guix packages it, and so on (**not checked**). The tile says *install the libdvdcss package for your system*, and links to [VideoLAN's page](https://www.videolan.org/developers/libdvdcss.html).

**The flatpak sandbox: can Trip use the host's libdvdcss?** Yes, with care. All of this *(ran, 29 November)* uses the installed Trip flatpak (`io.github.vresistor.trip`, GNOME 50 runtime, glibc 2.42) on a Fedora 44 Atomic host (glibc 2.43).
- **What the sandbox sees.** Flatpak's docs say `host` gives "access to all toplevel paths and subpaths of `/` except some reserved paths", and "paths provided by `host-etc, host-os` are mounted at `/run/host`". `host-os` is the "host's `/usr, /bin, /sbin, /lib{32, 64}, /etc/ld.so.cache, /etc/alternatives`" ([sandbox permissions](https://docs.flatpak.org/en/latest/sandbox-permissions.html), read). **So `host` does include `host-os`.**
  - Inside the Trip flatpak, `/run/host/usr`, `/run/host/etc` and `/run/host/os-release` are all there. `/run/host/usr/lib64` holds the host's `libdvdread.so.8` and `libdvdnav.so.4` *(ran)*.
  - A Flathub build that drops `--filesystem=host` could ask for just `--filesystem=host-os:ro` and still see these.
- **A bare-name load fails.** `dlopen("libdvdcss.so.2")` inside the sandbox gives "cannot open shared object file". The sandbox's library search is `/app/lib` and the runtime's, never `/run/host` *(ran; the sandbox's `/etc/ld.so.conf` lists only those)*. So libdvdread won't find the host's copy by itself.
- **A load by full path works**, for each of:
  - RPM Fusion's 1.5.0 build;
  - Arch's 1.6.0 build;
  - Homebrew's Linux 1.6.0 bottle.
  
  Each was copied out of a container or bottle, not installed on this host, and each loaded with all four `dvdcss_*` functions *(ran: Python `ctypes`)*. The host's own `libdvdread.so.8` also loaded from `/run/host/usr/lib64` by full path *(ran)*.
- **libdvdread really used it.** The host's libdvdread 7.0.1, loaded from `/run/host/usr/lib64`, opened a test ISO made with `dvdauthor`:
  - with no libdvdcss to be found, it said "libdvdread: Encrypted DVD support unavailable.";
  - with `LD_LIBRARY_PATH` set to a folder holding only a link named `libdvdcss.so.2` (to RPM Fusion's build), it printed `libdvdcss debug: opening target … using libc API for access`.
  
  So libdvdcss was found and handed the image *(ran)*.
- **Across glibc versions.** All three builds need only `libc.so.6`, with symbol versions no newer than `GLIBC_2.33` *(ran: `objdump -T`)*. Any runtime with glibc 2.33 or later can load them. GNOME 50 has 2.42.
  - A host much newer than the runtime could one day build libdvdcss against a newer glibc symbol. The load would then fail with a clear "version `GLIBC_2.xx' not found", and Trip would say so (5.4).
  - Debian's locally built 1.4.3 wasn't checked the same way, but it's built from the same code (**to find out**, cheaply).
- **What wasn't shown:** this host has no libdvdcss installed, so the real `/run/host/usr/lib64/libdvdcss.so.2` was never loaded. Everything went through Python, not our ffmpeg, and nothing encrypted was read. Phase D1 closes that.

**So Trip, in the flatpak, does this:**
1. Looks for `libdvdcss.so.2` in, in order:
   - `/run/host/usr/lib64/` (Fedora, openSUSE);
   - `/run/host/usr/lib/x86_64-linux-gnu/` (Debian, Ubuntu; `aarch64-linux-gnu` on ARM);
   - `/run/host/usr/lib/` (Arch);
   - `/home/linuxbrew/.linuxbrew/lib/` (Homebrew).
   
   On Fedora, `/run/host/usr/lib/x86_64-linux-gnu` doesn't exist *(ran)*, so the order costs nothing.
2. Makes a folder of its own, `<cache>/trip/dvdcss-lib/`, holding a single link `libdvdcss.so.2` to the file found.
3. Runs ffmpeg with `LD_LIBRARY_PATH` set to that folder only, and loads the file by full path in its own process (2.3).
4. **Never puts `/run/host/usr/lib64` itself on `LD_LIBRARY_PATH`.** That folder holds the host's whole glibc and everything else. ffmpeg would then mix the host's libraries with the runtime's, which breaks in ways that are hard to see.

Outside a flatpak (a plain Linux build, if one is ever made), the normal library search finds the distribution's copy. Only Homebrew's folder needs adding.

**Is there a Flathub-sanctioned extension point?**
- **There's no shared one.** Nothing in the GNOME or freedesktop runtimes carries libdvdcss. A search of Flathub's repositories finds it only inside individual apps (2.1) *(ran)*. The freedesktop SDK's `codecs-extra` extension wasn't checked element by element (**to find out**, though nothing suggests it's there).
- **There's one precedent for an app's own add-on:** [`fr.handbrake.ghb.Plugin.dvdcss`](https://github.com/flathub/fr.handbrake.ghb.Plugin.dvdcss), "Commercial DVD support for HandBrake".
  - It's on Flathub (`flatpak search dvdcss` finds it *(ran)*). It builds libdvdcss 1.4.3 from VideoLAN's git into `/app/extensions/dvdcss`, for x86_64 only *(read: its manifest and `flathub.json` at [be057d3](https://github.com/flathub/fr.handbrake.ghb.Plugin.dvdcss/tree/be057d329a4980fe3e4c1495fef8a608c03bf8aa))*.
  - It lives in Flathub's own organisation. It was started in 2017 by a Flathub maintainer, not by HandBrake *(read: its commit history)*.
  - HandBrake's manifest only declares the empty slot, with `"no-autodownload": true`. The user installs the add-on themselves, with `flatpak install flathub fr.handbrake.ghb.Plugin.dvdcss`.
- **Should Trip define its own slot that the user fills?** It could:
  - declare `io.github.vresistor.trip.Plugin` with `no-autodownload`, as HandBrake does;
  - have someone publish `io.github.vresistor.trip.Plugin.dvdcss`.
  
  But **who distributes it** is the whole question:
  - If this project writes and submits that add-on, the project is distributing libdvdcss again, only through Flathub. That's what the decision rules out.
  - If Flathub's maintainers or someone unconnected chose to, as with HandBrake's, it wouldn't be Trip's act. But it can't be planned on.
  - **Recommended:** no add-on for now. The GitHub flatpak reads the host's copy, as above, which covers every distribution with a package. For Flathub, declare the empty slot so that a third party *could* fill it, and say nothing more. Decision D-2.

### 2.8 Windows

**What VideoLAN publishes** *(ran: directory listings of [download.videolan.org/pub/libdvdcss](https://download.videolan.org/pub/libdvdcss/), 29 November)*:
- The newest releases are 1.6.0 (29 July 2026) and 1.5.0 (9 November 2025). **Both are source only**: a `.tar.xz` with `.asc`, `.md5`, `.sha1` and `.sha256`. The same is true of 1.4.3 and 1.4.0.
- **The last Windows DLLs are 1.2.12**, in `1.2.12/win32/` and `1.2.12/win64/`, dated 27 January 2012. 1.2.11 has the same.
  - The win64 one is a real `PE32+ … (DLL), x86-64` named `libdvdcss-2.dll`, the name libdvdread loads *(ran: `file`)*.
  - Its embedded version string reads `1.2.11`, not 1.2.12 *(ran: `strings`)*.
  - It's 14 years old. It lacks every fix since, including 1.5.0's rework and newer drives' quirks.
- **VLC's Windows install doesn't help.** VLC 3.0.24 links libdvdcss into `libdvdread_plugin.dll` and `libdvdnav_plugin.dll` (2.1). There's no separate DLL to load, and a VLC plugin can't stand in for one.

**Other sources:**
- **MSYS2** has `mingw-w64-libdvdcss` 1.6.0-1, for `ucrt64`, `mingw64`, `clang64` and `clangarm64` ([packages.msys2.org](https://packages.msys2.org/base/mingw-w64-libdvdcss), read).
  - The `ucrt64` package (`mingw-w64-ucrt-x86_64-libdvdcss-1.6.0-1-any.pkg.tar.zst` on repo.msys2.org) holds `ucrt64/bin/libdvdcss-2.dll`, an x86-64 DLL that imports only `KERNEL32`, `SHELL32` and the Universal C Runtime (`api-ms-win-crt-*`) *(ran: `objdump -p`)*. The C runtime is part of Windows 10 and 11, so it needs nothing else.
  - The `clangarm64` package has an ARM64 DLL of the same name *(ran)*.
  - It comes as a `.pkg.tar.zst` archive, which most people can't open without extra tools (**to find out:** whether Windows 11's own archive support or 7-Zip opens `.zst`).
- **HandBrake's Windows docs** used to point to VideoLAN's 2012 DLL. **To find out** what they say now.

**Where the DLL goes.**
- libdvdread calls `LoadLibraryExA("libdvdcss-2.dll", NULL, LOAD_WITH_ALTERED_SEARCH_PATH)`, then the same without the flag *(read: `dvd_input.c`)*. With a bare name, that's Windows' standard search: the loaded-module list, then "the folder from which the application loaded", the system folders, the current folder, then `PATH` ([Microsoft](https://learn.microsoft.com/en-us/windows/win32/dlls/dynamic-link-library-search-order), read).
- So the DLL works beside `ffmpeg.exe`, or in a folder on ffmpeg's `PATH`.
- **Recommended:** keep it out of the install folder, which Windows protects and an update replaces. Trip keeps it at `%LOCALAPPDATA%\trip\libdvdcss\libdvdcss-2.dll`, and:
  - puts that folder at the front of `PATH` for ffmpeg;
  - loads the file by full path in its own process (2.3).

**What the user does, in steps** (the wording is in 5.4):
1. Download libdvdcss for Windows from the source Trip links to (decision D-3: MSYS2's 1.6.0 package, or VideoLAN's 2012 DLL).
2. In Trip, choose *Use a file I downloaded…* and pick the file.
3. Trip checks it. If it's MSYS2's archive, Trip takes `libdvdcss-2.dll` out of it. It must be a 64-bit DLL with the four `dvdcss_*` functions. Trip then copies it to its own folder.
4. The disc carries on.

Step 3 keeps "the user installs it": the user found, chose and downloaded the file, and Trip only puts their file in place. It's the same pattern as *Choose…* for MakeMKV.
**Never run on Windows** (**to find out** in the Windows VM, phase D5):
- that libdvdread finds the DLL this way;
- that libdvdcss opens a drive given as `D:`;
- whether SmartScreen or Smart App Control objects to an unsigned DLL loaded by a signed or unsigned Trip.

### 2.9 macOS

**What's available:**
- **Homebrew:** `brew install libdvdcss`, 1.6.0, GPL-2.0-or-later. It has no dependencies, and bottles for Apple Silicon (`arm64_tahoe`, `arm64_sequoia`, `arm64_sonoma` and the next release) and Intel (`sonoma`) *(read: [formulae.brew.sh](https://formulae.brew.sh/formula/libdvdcss) JSON API)*. It installs to `/opt/homebrew/lib/` on Apple Silicon, `/usr/local/lib/` on Intel.
- **VideoLAN's `.pkg`:** the last is [`1.4.2/macosx/libdvdcss-1.4.2.pkg`](https://download.videolan.org/pub/libdvdcss/1.4.2/macosx/), from 4 February 2019 *(ran: listing)*.
  - It installs `/usr/local/lib/libdvdcss.2.dylib`, a **`Mach-O 64-bit x86_64` library only** *(ran: unpacked and `file`)*. Apple Silicon apps can't load it, unless they run under Rosetta.
  - It's signed "Developer ID Installer: VideoLAN (75GAHG3SZQ)", with a certificate that expired on 4 February 2024 *(ran: read from the package's table of contents)*. **To find out:** whether today's Installer still accepts it.
  - Not a route worth offering.
- **MacPorts** has a `libdvdcss` port in `/opt/local/lib` (**not checked**).

**Finding it.**
- libdvdread calls `dlopen("libdvdcss.2.dylib")`. For a bare name, Apple's `dlopen(3)` searches `DYLD_LIBRARY_PATH`, then the `LC_RPATH`s of the caller or the main program, then the current folder. Only "for old binaries" does it fall back to `/usr/local/lib/` and `/usr/lib/` ([dlopen(3)](https://keith.github.io/xcode-man-pages/dlopen.3.html), read).
- So **Homebrew's copy isn't found by default**: `/opt/homebrew/lib` is never searched, and even `/usr/local/lib` isn't for a newly built program.
- **The fix is in our build:** link ffmpeg and Trip with `LC_RPATH` entries `/opt/homebrew/lib`, `/usr/local/lib` and `/opt/local/lib`. libdvdread's bare-name load then finds Homebrew's or MacPorts' copy. It needs no environment variables, which matters because of the next point.

**Gatekeeper and library validation.**
- **Environment variables:** the same man page says that if the program is "codesigned with entitlements, then all environment variables are ignored". So `DYLD_LIBRARY_PATH` is no plan once Trip is signed. `LC_RPATH` is.
- **Library validation** is part of the Hardened Runtime. It "prevents a program from loading frameworks, plug-ins, or libraries unless they're either signed by Apple or signed with the same Team ID as the main executable". The exception is the `com.apple.security.cs.disable-library-validation` entitlement, and "Gatekeeper runs extra security checks on programs that have it disabled" ([Apple](https://developer.apple.com/documentation/bundleresources/entitlements/com.apple.security.cs.disable-library-validation), read).
- **What that means for Trip:**
  - **As planned now**, Trip is ad-hoc signed without the Hardened Runtime (cross-platform §6, C1), because notarising needs the owner's legal name. Library validation then doesn't apply, and a Homebrew dylib loads. Homebrew's Apple Silicon bottles are ad-hoc signed, which arm64 needs to run at all (cross-platform §6). **To find out** on a Mac.
  - **If Trip is ever notarised**, the Hardened Runtime comes with it. ffmpeg and Trip would then need `disable-library-validation` to load the user's libdvdcss, and Gatekeeper looks harder at programs with it. That's a cost to weigh then, not now.
  - **Quarantine:** Gatekeeper's prompts are about files with the quarantine flag. Files that Homebrew pours from a bottle aren't normally flagged (**to find out**: general knowledge, not read).

**What the user does:** install Homebrew if they haven't ([brew.sh](https://brew.sh)), then `brew install libdvdcss` in Terminal, then *Check again*. Two commands, but it means a terminal. **Never run on a Mac** (phase D5).

### 2.10 "Is installing ffmpeg on the system enough?"

**No.** What reads an encrypted DVD is libdvdcss, not ffmpeg.
- **ffmpeg never contains decryption code itself.** Its `dvdvideo` demuxer "does NOT have decryption code of any kind" (ffmpeg-formats, *read*).
- **A system ffmpeg that reads DVDs** does it through libdvdread, which looks for libdvdcss exactly as Trip's will.
  - Arch's ffmpeg 9.1 and Debian trixie's `libavformat61` (7.1.5) depend on libdvdread and libdvdnav *(ran: Arch package JSON; `apt-cache depends`)*. So does Fedora's own `libavformat-free` *(ran: `dnf repoquery --requires`)*.
  - None of them depends on libdvdcss. Installing them adds nothing that decrypts.
  - RPM Fusion's `ffmpeg-libs` 8.1.3 lists no libdvdread at all *(ran)*.
  - Homebrew's ffmpeg doesn't depend on libdvdread *(ran: `brew info --json`)*.
- **The exception is BtbN's builds**, popular on Windows, which link libdvdcss in (0.1). That's why Trip can't bundle them.
- **And Trip uses its own ffmpeg anyway.** It doesn't look for the system's.

So the plain answer on the tile is: *installing ffmpeg won't help. What's needed is libdvdcss.*

### 2.11 Flathub

- Flathub's requirements say nothing about DRM or copy protection. They ask that content "allow legal redistribution" *(read)*.
- Trip's Flathub build would contain nothing that decrypts. So libdvdcss stops being a question for the submission. Only `--filesystem=host` and `--device=all` still need their reasons (`packaging/flatpak/io.github.vresistor.trip.yml` gives them).
- The host's libdvdcss is found through `/run/host` (2.7), which `host-os:ro` alone would also give.
- Whether to declare an empty add-on slot is decision D-2.

### 2.12 Windows signing

- `cross-platform.md` §6.1 and C1 recommended **SignPath Foundation**, the only free signature that keeps the pseudonym. Its terms ([signpath.org/terms](https://signpath.org/terms), read) say:
  - "The project may not contain any proprietary, non open-source component".
  - "Software must not include features designed to … circumvent security measures of their execution environment".
  - The page doesn't mention DRM or copy protection.
- **With nothing that decrypts in the build, the question the 28 November plan raised goes away.** The Windows download contains Trip, our ffmpeg and the other GPL tools. Trip *loading* a DLL the user supplies is ordinary plug-in behaviour.
- **Still worth saying plainly when applying:** "Trip can use libdvdcss if the user installs it; it doesn't include it." That avoids a surprise later. C1's question to SignPath stays as it was.

---

## 3. Choosing the main film among decoy titles

### 3.1 How others pick it

- **HandBrake** (`hb_dvdnav_main_feature`, *read*):
  1. Finds the longest title as a fallback.
  2. Runs the disc's own program the way a player would: first-play, then the root menu, then the title menu. It follows buttons (`try_menu`, `try_button`) to see which title actually plays.
  3. Keeps what the menus lead to, unless all three hold:
     - the longest title is more than 1.43 times as long (the code tests `longest × 0.7 > found`);
     - what the menus found is under 30 minutes;
     - more than ten titles are over 30 minutes, and their average is far from what the menus found.
  4. Only then does it take the longest.
  - In short: **trust what a player would play, and fall back to the longest only on discs full of long titles.** That last case is the Disney 99-title one.
- **ffmpeg** doesn't pick: title 1 unless told (1.1).
- **lsdvd** reports the "Longest track" (general knowledge; not read here).
- **MakeMKV** has its own closed handling of structure protection. Trip's scan today keeps the longest unique title for a film (`makemkv::select`).

### 3.2 What Trip does

The rule from `steps-know-only-their-wires`: Video disc *offers* candidates and facts; **Choose** weighs them and asks when unsure.

**Video disc records, per DVD title:**
- its length;
- its chapters;
- its title set (`TITLE_SET`, as MakeMKV's attribute 49 does now);
- its **cell list**;
- the audio and subtitle streams;
- whether it's **what the disc plays first**. That comes from libdvdnav's VM, as HandBrake does: first-play, then the title menu's default button, then the root menu's. It's a fact on the disc, `plays_first`.

The scan reads only the IFO files, which aren't encrypted, so it works before libdvdcss is installed. The tile can list the titles and ask for libdvdcss at the same time.

**Duplicates:**
- Two titles with the same cell list are the same video, exactly. That's better than today's "same length, within 8 MB" test, which stays for Blu-ray.
- A title whose cells are all inside another's, in order, is an extract ("chapter 3 on its own").

**Decoys** (the Disney 99-title pattern): many titles within a few seconds of the same length, with the same chapters, using the same cells in different orders.
- Video disc doesn't call them decoys. It records `same_length_group = N`.
- **Choose** decides:
  - If `plays_first` is set and it's within 2% of the longest group, it's the film.
  - If not, Choose **asks**, with the existing per-title question. Each title gets its length, chapters, and "what a player plays first", if anything. A "Show me" button plays ten seconds from the middle of each (**to find out**: whether a preview fits the drawer; if not, just the facts. On an encrypted disc it needs libdvdcss).
- An episode disc's play-all title is already handled by `select`.

**Honest limits:** if the menus are built to mislead a player too, `plays_first` is wrong. A disc whose real title isn't what a player plays is rare (**to find out**). On those, Trip asks rather than guesses. That's slower than MakeMKV, never silently wrong, and the `rip` fact records which title was taken and why.

---

## 4. Read errors and structural protection

**What the protections do.** ARccOS (Sony, from about 2005) and RipGuard (Macrovision) plant unreadable sectors in cells that no menu path plays. A player never goes there. A tool that copies whole VOB files does.

**What the built-in reader does:**
- **ffmpeg `dvdvideo` follows the title's program chain through libdvdnav**, the same path as a player. So it should never read the planted sectors (**to find out** on a real ARccOS disc).
- If it does hit one, it stops with "Unable to read next block of PGC" (1.1), and the title fails. That's honest, but there's no recovery.
- **The Video disc scan** reads only IFO files, never VOBs, so planted sectors don't affect it.

**When a title fails, the Rip card already offers retries** (`rip_info`: *Read again*, *Skip this video*). Add:
- **Copy it first, then rip** (option C, held back from 1.1):
  - copy only the chosen title's cells to the work folder with libdvdread, retrying each bad sector a few times;
  - fill what can't be read with zeros, and record a sector map as the CD and game Rip already do;
  - then run `dvdvideo` on the copy.
  - The title then rips, with a note saying how many sectors were lost and roughly where ("2 seconds at 1:12:40").
- **Read it with MakeMKV.** This appears only if MakeMKV has been set up (section 5). If it hasn't, the option isn't there. On a failed title, the card doesn't nag about MakeMKV.

**Real scratches versus planted sectors.** A planted sector sits in a cell the chosen title doesn't use, so the cell-only copy never touches it. A scratch is in cells the title does use, and shows up as a sector-map gap. Trip can say which kind of trouble a disc had.

---

## 5. The tiles

### 5.1 Options

**A. One Video disc tile that tells DVD from Blu-ray itself** (the owner's direction).
- `media::current_profile` already reads the drive's profile: 0x10–0x2B is DVD, 0x40–0x43 Blu-ray *(read: `media.rs`)*.
- Off Linux, or when the drive won't say, the fallback is opening the disc: `VIDEO_TS/VIDEO_TS.IFO` means DVD, and `BDMV/index.bdmv` means Blu-ray.

**B. Separate DVD and Blu-ray tiles or recipes.**
- **Against:** people own both, often in one box set. A recipe per disc type means choosing before the disc goes in, which is the question the owner hoped to avoid. Everything after the scan is the same for both: TMDb, Choose, Smaller video, Folder.
- **For:** nothing that A can't do.

**Recommendation: A, with no DVD/Blu-ray option.**
- The disc decides.
- **MakeMKV is reached three ways:**
  - a Blu-ray going in;
  - an encrypted DVD going in with no libdvdcss found, where MakeMKV is offered beside libdvdcss (5.4);
  - a DVD title that failed, with MakeMKV set up (section 4).
- **"For DVDs if they prefer"** is one setting, *DVDs: read with Trip / with MakeMKV*. It's shown on the Video disc tile only once MakeMKV is set up. It's the D-5 decision.
  - It's off by default, so nobody who hasn't chosen MakeMKV ever sees it.
  - Choosing MakeMKV on the encrypted-DVD question doesn't switch it on. It reads that disc only; the tile then offers the setting in one line (*Read every DVD with MakeMKV?*).

### 5.2 Where MakeMKV's setup lives

**Today:**
- the setting is app-wide (`app/src/makemkv.rs`, the `makemkv` file in the config folder);
- any recipe with `video-disc` or `rip-video` can't start until it's chosen (`Model::makemkv_blocks`);
- the step's sidebar shows the MakeMKV page first while it isn't set up (`tray.rs`, `makemkv_page`).

**The change:**
1. **A recipe never waits on MakeMKV, or on libdvdcss, to start.** `runs_makemkv` and `makemkv_blocks` stop blocking Start. A recipe with no Blu-ray and no encrypted DVD in it never mentions either.
2. **The Video disc tile asks when a disc needs something that isn't there:**
   - a Blu-ray, with MakeMKV not set up: *"Blu-ray needs MakeMKV"* (5.3);
   - an encrypted DVD, with no libdvdcss found: *"This DVD is encrypted"* (5.4).
   
   In both cases the disc waits in the tile, like a question. Once it's sorted, the same disc carries on, and nothing is ejected.
3. **For MakeMKV, the OK is choosing *Use this* or a file.** MakeMKV is run once for its version, and nothing of it runs before that (today's rule, kept).
4. **For libdvdcss, there's no OK to give.** Trip loads a library the user installed for that purpose. It doesn't run a program, and the library does nothing until a disc is read. The tile shows which copy is in use (5.4).
5. **The MakeMKV approval stays app-wide.** One install serves every recipe, and asking per recipe would mean asking again for the same file. Once given:
   - **On every Video disc tile's sidebar**, under its settings, a quiet row shows *MakeMKV 2.0.0, for Blu-ray* · *Change…* · *Don't use MakeMKV*, as `makemkv_page` shows it now. It's shown on each tile and chosen once, like TMDb's app-wide API key (`ParamSpec::app_wide`).
   - **The beta key** row sits under it: *Keep the free beta key up to date* (today's `key_updates`). Under that, the key's state: *Registered*, *Beta key, valid until end of November 2026*, or *Beta key expired*. These come from what MakeMKV says and from `key.rs` reading its settings. They're only read after the approval.
6. **Before any Blu-ray, and while MakeMKV isn't set up,** the Video disc sidebar shows only one quiet line: *Blu-ray discs need MakeMKV, which you'd choose when one goes in.* It has no buttons and nothing to scan for.
7. **The app-level MakeMKV page** (`Page::MakeMkv`) goes. The owner asked for the tile rather than an app setting, and the tile's row (5) shows the same controls. Revoking is *Don't use MakeMKV* on any Video disc tile.
8. **Rip** follows what Video disc found. It runs `media == "Blu-ray"` through MakeMKV. A DVD goes through the built-in reader, unless the user picked MakeMKV for that disc, that title, or every DVD.

**The facts the tiles pass:**
- a `reader` fact (`trip` or `makemkv`) on the disc, set by Video disc;
- an `encrypted` fact (`yes`, `no`, `unknown`) on a DVD, from 2.5's checks;
- a `libdvdcss` fact (the path and version used, or `none`) for the run record;
- per title, `dvd_title` (the DVD title number), next to today's `makemkv_id`.

### 5.3 Sketch

The tile, then its sidebar, for a DVD (nothing to set up):

```
 ┌───────────────────────────┐
 │ ◉ Video disc              │
 │ 1 of 14 videos            │
 │ Video 1 · 1:57:30         │
 └───────────────────────────┘

 Video disc ─────────────────────────────── Done
 list the films and episodes on it

 Progress   Settings
 ─────────────────────────────────────────────────
 DVD · STAR_WARS_IV · 14 videos
  ✓ Video 1   1:57:30, 50 chapters, English 5.1,
              French, plays first
  · Video 2   1:57:31, duplicate of video 1
  · Video 3   0:04:12, 1 chapter
  …
 ─────────────────────────────────────────────────
 Skip videos shorter than      [ 60 ] s

 Encrypted DVDs: read with libdvdcss 1.6.0
   (/usr/lib64/libdvdcss.so.2)

 Blu-ray discs need MakeMKV, which you'd choose
 when one goes in.
```

A Blu-ray goes in, with MakeMKV not set up:

```
 ┌───────────────────────────┐
 │ ◉ Video disc        Needs │
 │ Blu-ray needs MakeMKV     │
 │ Choose where it is        │
 └───────────────────────────┘

 Video disc ────────────────────────── Needs you
 Blu-ray needs MakeMKV
 ─────────────────────────────────────────────────
 Blu-ray discs are read by MakeMKV, which doesn't
 come with this app. Trip only runs it if you
 say so.

 Found on this computer
   MakeMKV (Flatpak)                  [ Use this ]

 [ Choose… ]   Get MakeMKV ↗

 The disc stays in the drive and carries on once
 MakeMKV is chosen.
```

Afterwards, on any Video disc tile's Settings:

```
 Skip videos shorter than      [ 60 ] s

 MakeMKV, for Blu-ray
   MakeMKV (Flatpak) · v2.0.0 · beta key, valid
   until end of November 2026
   [ Change… ]  Don't use MakeMKV
   [✓] Keep the free beta key up to date
   [ ] Read DVDs with MakeMKV too
```

**The wording of `WHY` changes.** Today it says MakeMKV "gets round copy protection" as the reason it isn't bundled. That reason now stands for libdvdcss too: Trip ships nothing that decrypts. MakeMKV's EULA does allow redistribution, and a separate program beside a GPL app is allowed too (cross-platform §5.1). So the reasons are these:
- **It decrypts copy protection.** Trip ships nothing that does, and leaves it to the user to install.
- **It's proprietary.** SignPath refuses "any proprietary, non open-source component", and Flathub builds from source.
- **Its beta key runs out** in step with MakeMKV's own releases, not ours.

So `WHY` says: *Blu-ray discs are read by MakeMKV, which doesn't come with this app. Trip only runs it if you say so.* The fuller reason lives in `THIRD-PARTY.md`, not on the tile.

### 5.4 The encrypted-DVD step: wording for the build

This section is meant to be copied. Text in `{braces}` is filled in by Trip.
Lines marked *(Linux: …)* show only on that system. Commands go in a box with a
**Copy** button. Links open in the browser.

**When it shows:** a DVD is in, Video disc has listed its titles (the IFO files
aren't encrypted, 3.2), the disc is encrypted (2.5), and no libdvdcss was found
(2.7 to 2.9). If MakeMKV is set up and *Read DVDs with MakeMKV too* is on, this
never shows: the disc goes to MakeMKV.

**The tile:**

```
 ┌───────────────────────────┐
 │ ◉ Video disc        Needs │
 │ This DVD is encrypted     │
 │ Install libdvdcss to read │
 └───────────────────────────┘
```

**The sidebar, top part (every system):**

> **This DVD is encrypted**
>
> Most DVDs from a shop are. Trip reads them with libdvdcss, a free library
> from VideoLAN, the people who make VLC. Trip doesn't come with it: you
> install it yourself, once, and Trip finds it.
>
> Installing ffmpeg won't help. What's needed is libdvdcss.

**Then one block for the system Trip is running on.** Trip picks it from
`/run/host/os-release` in the flatpak, or `/etc/os-release` (`ID` and
`ID_LIKE`, plus `VARIANT_ID` or `/run/ostree-booted` for Atomic), and the
presence of `/home/linuxbrew/.linuxbrew/bin/brew`.

*(Linux: Arch, Manjaro, EndeavourOS)*

> **On {Arch Linux}**, open a terminal and run:
>
> ```
> sudo pacman -S libdvdcss
> ```

*(Linux: Fedora)*

> **On Fedora**, libdvdcss is in RPM Fusion. Open a terminal and run:
>
> ```
> sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
> sudo dnf install rpmfusion-free-release-tainted
> sudo dnf install libdvdcss
> ```
>
> Skip the first line if you already use RPM Fusion. More about it: RPM Fusion's guide ↗

(The first line is left out when Trip sees `rpmfusion-free.repo`. The link is
<https://rpmfusion.org/Howto/Multimedia>.)

*(Linux: Fedora Atomic with Homebrew, such as Bluefin or Aurora)*

> **On {Bluefin}**, open a terminal and run:
>
> ```
> brew install libdvdcss
> ```
>
> No password or restart is needed.

*(Linux: Fedora Atomic without Homebrew, such as Silverblue)*

> **On {Fedora Silverblue}**, libdvdcss is in RPM Fusion, added to the system
> with rpm-ostree. Each step needs a restart. Open a terminal and run:
>
> ```
> sudo rpm-ostree install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm
> ```
>
> Restart, then:
>
> ```
> sudo rpm-ostree install rpmfusion-free-release-tainted
> ```
>
> Restart, then:
>
> ```
> sudo rpm-ostree install libdvdcss
> ```
>
> Restart once more. Or, if you use Homebrew: `brew install libdvdcss`.

(Not run yet; 2.7. Leave this block out of the first build if D1 hasn't tested it.)

*(Linux: Debian)*

> **On Debian**, open a terminal and run:
>
> ```
> sudo apt install libdvd-pkg
> sudo dpkg-reconfigure libdvd-pkg
> ```
>
> The second command downloads libdvdcss from VideoLAN and builds it on your
> computer. If it asks about automatic upgrades, either answer is fine.
> If `apt` can't find libdvd-pkg, turn on the "contrib" section first: Debian's guide ↗

(Link: <https://wiki.debian.org/SourcesList>.)

*(Linux: Ubuntu, Linux Mint, Pop!_OS and others based on Ubuntu)*

> **On {Ubuntu}**, open a terminal and run:
>
> ```
> sudo add-apt-repository multiverse
> sudo apt install libdvd-pkg
> sudo dpkg-reconfigure libdvd-pkg
> ```
>
> The last command downloads libdvdcss from VideoLAN and builds it on your
> computer. If it asks about automatic upgrades, either answer is fine.

*(Linux: anything else)*

> **On {your system}**, install the package called libdvdcss (sometimes
> libdvdcss2) from your system's software source. About libdvdcss: VideoLAN ↗

(Link: <https://www.videolan.org/developers/libdvdcss.html>.)

*(Windows)*

> **On Windows**, libdvdcss comes as a file called libdvdcss-2.dll.
>
> 1. Download it: {libdvdcss for Windows ↗}
> 2. Come back here and choose the file you downloaded.
>
> [ Use a file I downloaded… ]
>
> Trip checks the file, keeps a copy in its own folder, and uses it for
> encrypted DVDs from now on.

(The link depends on D-3. After *Use a file I downloaded…*, a wrong file gets
*"That file isn't libdvdcss. Choose libdvdcss-2.dll, or the file you
downloaded that contains it."* A 32-bit DLL gets *"That's the 32-bit version.
Trip needs the 64-bit one (win64)."*)

*(macOS)*

> **On a Mac**, libdvdcss is easiest to get with Homebrew.
>
> 1. If you don't have Homebrew, install it: brew.sh ↗
> 2. Open Terminal and run:
>
> ```
> brew install libdvdcss
> ```

**The sidebar, under the block (every system):**

> [ Check again ]
>
> The disc stays in the drive and carries on once libdvdcss is found.

**Then the other route:**

> **Or read this DVD with MakeMKV**
>
> MakeMKV can read encrypted DVDs and Blu-ray discs. It doesn't come with
> Trip either, and it isn't free software.
>
> [ Choose MakeMKV… ]   Get MakeMKV ↗

If MakeMKV is already set up, that becomes:

> **Or read this DVD with MakeMKV**
>
> [ Read with MakeMKV ]

**What *Check again* says:**
- **Found:** the tile carries on. Its sidebar keeps one line, *Encrypted DVDs: read with libdvdcss {1.6.0} ({path})*, under Settings (5.3).
- **Still not found:** *"Still not found. Trip looked in {the folders it checked}."* The folders are listed in small type, so someone helping can see them.
- **Found but won't load:** *"Found libdvdcss at {path}, but it wouldn't load: {the loader's message}."* For example, a glibc too new for the runtime (2.7), or the wrong architecture.
- **Found, but the picture didn't come out** (2.5): *"The picture didn't come out right. libdvdcss couldn't read this disc's keys."* That's followed by the MakeMKV route.

**Words never used here:** "decrypt", "crack", "bypass", "remove protection", and
"unlock". The tile says what the disc is ("encrypted") and what reads it
("libdvdcss"), and nothing about getting round anything (2.2, point 2).

---

## 6. Blu-ray: MakeMKV stays required

- **AACS:** libaacs ships no keys. VideoLAN says it "DOES NOT provide any decryption key" *(read: videolan.org/legal)*.
  - Each disc needs its key from a community `KEYDB.cfg`, or keys derived from processing keys that newer discs revoke (MKB versions).
  - Coverage of recent discs is patchy (`portability.md` §5, not re-verified here).
- **BD+** needs libbdplus and its VM files, and works on a subset of discs.
- **UHD** needs a drive in LibreDrive mode as well, which is MakeMKV's own.
- **libaacs and libbdplus stay out of Trip**, as libdvdcss does. Telling the user to install them as well would still leave them hunting for keys, so Trip doesn't offer that route.
- **What a Blu-ray shows with no MakeMKV:** the *Needs* tile in 5.3. If they choose *Don't use MakeMKV*, the disc is ejected and the run record says *"Blu-ray: not read, MakeMKV isn't set up"*. Nothing else is tried.

---

## 7. Testing without a pile of protected discs

| Layer | How | Proves |
|---|---|---|
| Scan logic (duplicates, decoys, `plays_first`, Choose's decisions) | Recorded scans as JSON fixtures, like `video/sim.rs`, through the same `record` and `select` | Choosing, with no disc |
| The built-in reader, end to end | **Test ISOs made in CI with `dvdauthor`**, then `genisoimage -dvd-video`. Proven here: three titles in two title sets, two audio languages, a `spumux` subtitle, chapters *(ran, in a Fedora 44 container; `xorriso -as mkisofs` lacks `-dvd-video`, so use `genisoimage`)*. Also add a 30-title image of one VOB cut into cells, to stand in for decoys (**to find out**: whether `dvdauthor` lets PGCs share cells; if not, write the IFO by hand) | Remux, streams, chapters, palette, title choice |
| Finding the user's libdvdcss | In CI, with no libdvdcss: our ffmpeg logs "Encrypted DVD support unavailable." on the test ISO (2.4). Then, in a test job only, a libdvdcss from the distribution (`apt install libdvd-pkg` and `dpkg-reconfigure` on the runner, or Arch's package in a container) placed as 2.7 says: ffmpeg logs `libdvdcss debug: opening target`, as it did by hand *(ran)*. The test job's libdvdcss never goes near a bundle | Each folder in 2.7's list, the one-link folder, *Check again*, and the "won't load" message |
| Read errors | The test ISO on a loop device under device-mapper `dm-error` for chosen sectors, on a CI runner with sudo (**to find out**: GitHub's `ubuntu-24.04` allows `dmsetup`) | "Copy it first", the sector map, the error wording |
| CSS | Can't be faked: making an encrypted image needs the keys. Real discs only, with libdvdcss installed on the test machine | That keys are found and the picture decodes |
| Encrypted-or-not detection (2.5) | Real discs: an encrypted film and an unencrypted home-made DVD-R, in both drives | The tile asks only when it should |

**Real discs for the owner to try, in this order:**
1. An ordinary CSS film from before 2005: the plain case. First with no libdvdcss (the tile asks), then with it installed through each route on this machine: Homebrew, then a layered RPM Fusion if the owner is willing.
2. A TV season disc with a play-all title.
3. A Disney DVD from about 2007–2012, the 99-title kind.
4. A Sony DVD from about 2006–2010, for ARccOS.
5. A disc from another region, to see what an RPC-2 drive does with a CSS disc from elsewhere (**to find out**).
6. A scratched disc.

For each, rip with Trip and with MakeMKV, then compare:
- same title chosen;
- same streams and chapters;
- `ffprobe` durations;
- picture decodes all the way through.

Both drives here (MATSHITA UJ240AS, Lite-On eHAU324) read DVDs.

---

## 8. Phases

| Phase | What | Done when |
|---|---|---|
| **D0** Ship nothing that decrypts | Build our own ffmpeg (2.3) as a flatpak manifest module: libdvdread with `-Dlibdvdcss=disabled`, libdvdnav, `--enable-libdvdread --enable-libdvdnav`, dynamically linked. CI's check becomes 2.4's four, and fails rather than skipping the upload. `PROVENANCE.txt` names the libdvdread, libdvdnav and ffmpeg sources. Rewrite the text that still assumes BtbN or bundling: `THIRD-PARTY.md`, `portability.md` §5, `cross-platform.md` §5.1 and C1, and the comments at the top of `video/makemkv.rs` and `app/src/makemkv.rs`. Then `WHY`'s wording (5.3) | CI builds and uploads a bundle. Its ffmpeg has `dvdvideo`, rips the test ISO, carries none of libdvdcss's messages, and logs "Encrypted DVD support unavailable." A deliberately planted `makemkvcon` string fails the build |
| **D1** Rip a DVD title with ffmpeg, and find the user's libdvdcss | For a DVD, Video disc lists titles by probing `-f dvdvideo -title 1, 2, …` with ffprobe until "Stream not found" (proven in 0.5). That gives each title's length, streams and chapters, and its DVD title number for Rip. Rip uses `-f dvdvideo -title N`, with `DVDCSS_CACHE` and the picture check (2.5). Finding libdvdcss as 2.7 says, with the one-link folder. The encrypted-DVD tile (5.4) for Linux, with the "is it encrypted" check from the drive (2.5). This is a bridge until D2: it has no cells, so duplicates fall back to today's length-and-size test | A test ISO title rips to MKV in CI. One real CSS DVD shows the tile with no libdvdcss, then rips after `brew install libdvdcss` and *Check again*, on Linux, with no MakeMKV run |
| **D2** The scan in-process | `dvd-sys` (1.2): titles, cells, streams, `plays_first`. Duplicates by cells. It loads the user's libdvdcss by full path (2.3). Video disc records them | Video disc lists a real DVD with the same titles as MakeMKV, on both drives, and Choose picks the same film on discs 1–3 of section 7 |
| **D3** MakeMKV on the tile | 5.2's steps 1–8: no Start block; the *Needs* tile on a Blu-ray; MakeMKV as the other route on an encrypted DVD; the quiet line; the app-wide row on each tile; the key state. Tests with a stand-in MakeMKV check no process starts before *Use this* | A DVD recipe runs start to finish with MakeMKV never set up. A Blu-ray in the same recipe asks on the tile and carries on after approval. An encrypted DVD with no libdvdcss rips through *Choose MakeMKV…* |
| **D4** Bad discs | *Copy it first, then rip*, the sector map, *Read with MakeMKV* when set up. dm-error tests | Discs 4 and 6 of section 7 either rip, or fail with words that say what happened |
| **D5** Windows and macOS | Our ffmpeg and `dvd-sys` for each OS (2.3). Windows: *Use a file I downloaded…*, the DLL in Trip's own folder, and `PATH` for ffmpeg (2.8). macOS: the `LC_RPATH`s (2.9). Drive names (`D:`, `/dev/rdisk2`) per cross-platform §2.3 | Disc 1 rips in the Windows VM with the DLL chosen per D-3. macOS per cross-platform C2, with Homebrew's libdvdcss |
| **D6** Flathub | The modules in 2.3. The empty add-on slot, if D-2 says so (2.7) | Accepted |

D0 can start now, and must come first: until it lands, CI publishes no bundle at all.

---

## 9. Risks

| Risk | Fallback |
|---|---|
| A takedown claim against Trip over the links or instructions on the tile (*Corley*, 2.2) | Links go only to the distributors' own pages (2.2, point 3). If a claim comes anyway, the links can become plain names ("search for libdvdcss in your software source") without changing anything else. Decision D-4 |
| A distribution drops or renames its package (as Debian builds an old 1.4.3) | The tile's per-OS blocks are text in one place. The "anything else" block still works. The run record says which libdvdcss was used |
| The host's libdvdcss is built against a newer glibc than the runtime has | The load fails with the loader's own message, and the tile says so (5.4). Homebrew's or a distribution's older build still works. Moving to a newer runtime fixes it |
| Windows has no current official DLL (2.8) | MSYS2's 1.6.0, or VideoLAN's 2012 one (D-3). MakeMKV is always offered beside it |
| A Homebrew dylib won't load in a signed macOS Trip | Trip stays without the Hardened Runtime while it's ad-hoc signed (2.9). If it's ever notarised, add `disable-library-validation` and weigh Gatekeeper's extra checks then |
| A key isn't found and ffmpeg writes noise | The picture check (2.5) fails the title and says so, and offers MakeMKV |
| ffmpeg hits a bad sector and stops | *Copy it first, then rip* (section 4). Then *Read with MakeMKV*, if set up |
| `plays_first` is wrong on some discs | Choose asks whenever the long titles are crowded (3.2) |
| An RPC-2 drive won't read another region's disc without its region set | **To find out.** If so, the card says which region the disc is and that the drive is set to another. Trip never changes a drive's region, since drives allow only a few changes |
| Detecting "encrypted" from the drive fails on some USB drives | Fall back to the sector check, then to ffmpeg's "Encrypted DVD support unavailable." plus the picture check (2.5). The tile then says *"This DVD may be encrypted"* |
| Someone's build of Trip links libdvdcss in by accident (`-Dlibdvdcss=auto` on a machine that has it) | `disabled`, never `auto` (1.2). CI's check (2.4) catches it in our builds |

---

## Decisions for the owner

**Settled:**
- Trip ships nothing that decrypts (owner, 29 November, reversing 28 November's bundling). libdvdcss and MakeMKV are each an explained step the user takes.
- One Video disc tile tells DVD from Blu-ray.
- MakeMKV's OK is asked on that tile and remembered app-wide.

**D-1. Withdrawn.** The 28 November question about SignPath and libdvdcss falls away. There's nothing that decrypts to declare (2.12).

**D-2. A Flathub add-on slot for libdvdcss?**
- **Recommended:** the GitHub flatpak reads the host's libdvdcss (2.7). It needs no add-on.
- For a Flathub build, declare an empty `io.github.vresistor.trip.Plugin` slot with `no-autodownload`, as HandBrake does. The project never writes or submits the add-on that would fill it.
- The other way is no slot at all. That's simpler, and if nobody else ever fills it, nothing's lost.

**D-3. Which Windows libdvdcss does the tile point to?**
- **Recommended:** MSYS2's `ucrt64` 1.6.0 package page ([packages.msys2.org](https://packages.msys2.org/base/mingw-w64-libdvdcss)), with Trip unpacking the archive the user chose (2.8). It's current and needs nothing else on Windows 10 or 11, but MSYS2's site isn't made for ordinary users.
- The other way is VideoLAN's own `1.2.12/win64/libdvdcss-2.dll`. It's a plain file from libdvdcss's own maker, but it dates from 2012.
- Either way, MakeMKV sits beside it. On Windows it may be the route most people take.

**D-4. How direct should the tile's links be?**
- **Recommended:**
  - Linux shows commands for the distribution's own package manager, and links only to the distributors' guides.
  - macOS links to brew.sh and gives the command.
  - Windows links to the package page (D-3).
  - Never a file Trip hosts, mirrors or downloads by itself.
- *Corley* barred knowingly linking to DeCSS in order to spread it. Pointing at VideoLAN, RPM Fusion, Debian, Arch and Homebrew, which distribute it openly, is a much weaker case. But it isn't nothing.
- The cautious way is names only ("install libdvdcss from your software source"). That's safer, but much less helpful.

**D-5. Should Trip be able to read every DVD with MakeMKV?** (the owner's "or for DVDs if they prefer")
- **Recommended:** yes, as one setting, *Read DVDs with MakeMKV too*. It's shown only once MakeMKV is set up, and off by default (5.1, 5.3).
- MakeMKV for a single DVD is also offered on the encrypted-DVD question (5.4), and as a retry on a title that failed (section 4).
