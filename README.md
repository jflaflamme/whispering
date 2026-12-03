# whispering

Live transcription of your microphone and your speakers (the other side of a call) in the terminal, fully local, using [Lemonade](https://github.com/lemonade-sdk/lemonade) and Whisper.

```
10:02:11 spk  Can everyone see my screen?
10:02:15 mic  Yes, go ahead.
mic>
spk> So the first thing on the agenda is
```

## Install

```sh
curl -fsSL https://raw.githubusercontent.com/jflaflamme/whispering/main/install.sh | sh
```

The installer puts `whispering` in `~/.local/bin`, installs `uv` if it's missing, checks that Lemonade is running, and downloads the `Whisper-Large-v3-Turbo` model (about 1.5 GB) if it isn't already there. It does not install Lemonade itself (that needs `sudo`), but tells you how if it's missing.

## Requirements

- Linux with PipeWire or PulseAudio (`parec`, from `pulseaudio-utils`).
- Lemonade Server from the `lemonade-team/stable` PPA, running on port 13305. Tested with 11.9.0 on Ubuntu 26.04. Ubuntu's own archive has an older 10.2.0, which has not been tested.

Check and, if needed, install or update Lemonade:

```sh
apt-cache policy lemonade-server   # want 11.9.0 or newer, from the PPA
lemonade status                    # "Server is running on port 13305"

sudo add-apt-repository ppa:lemonade-team/stable
sudo apt update && sudo apt install lemonade-server
sudo systemctl restart lemond
```

## Use

```sh
whispering                   # mic + speakers, default devices
whispering -o meeting.txt    # save to a chosen file
whispering --no-save         # screen only
whispering --no-mic          # only the other side
whispering --no-spk          # only your mic
whispering --list            # list audio sources
whispering --mic <source> --spk <sink>.monitor
whispering -m Whisper-Tiny   # faster, less accurate
whispering --mic-gain 2      # boost a quiet mic
whispering --pause 1.5       # longer pause before a line ends (default 0.8 s)
whispering --threshold 0.03  # louder sound needed to count as speech (default 0.01)
whispering --language km     # Khmer, with a local Khmer model (see below)
whispering --speakers        # tell the voices on the other side apart: spk A, B, C
whispering --summary         # summarise at the end without asking
whispering --summarize FILE  # summarise an existing transcript
whispering --spk-language km # you in English, the other side in Khmer
whispering --language mixed --km-url <server>  # Khmer and English per piece (needs a speech server)
whispering --later           # record only now, transcribe later (see below)
whispering --transcribe-queued  # transcribe what --later recorded
```

- Finished lines scroll with a timestamp, `mic` in cyan and `spk` in yellow. The grey lines at the bottom show text still being recognised. A line is finalised when the speaker pauses for 0.8 s (change with `--pause`).
- Every finished line is saved as it happens to `~/transcripts/YYYY-MM-DD_HHMM.txt` (format `HH:MM:SS [mic|spk] text`). The path is printed at startup.
- Press Ctrl+C to stop. An unfinished sentence is saved with `[cut]` on the end.
- The mic and speaker side are the ones your call app is using (for example the headset your browser call records from), found at startup. With no call app recording, the system defaults are used. Restart after switching headset or output.

## Speaker labels

With `--speakers` (or `speakers = on` in `~/.config/whispering/config`), lines from the other side are labelled by voice instead of one shared `spk`:

```
15:02:31   spk A  We still have no answer from the supplier.
15:02:40   spk B  I can help with that.
15:02:44   spk ?  Yeah.
```

While someone is talking, the grey line at the bottom already shows a live guess (`spk B…`), checked every 1.5 seconds.

**In a meeting room** (the laptop's mic in the middle of the table, no call), record the mic only and label it:

```sh
whispering --no-spk --speakers --voices 2    # two people at the table: mic A, mic B
```

`--speakers` labels the other side of a call, or the mic when it is the only side. `--speakers mic`, `spk` or `both` chooses explicitly (for a room that is also on a call, `both`). Each side has its own letters: `mic A` and `spk A` are different people. A room mic hears people at different distances, so quiet or far voices may need `--mic-gain`.

- A small helper, `speakers.py`, computes a voiceprint for each stretch of speech with the 3D-Speaker ERes2Net model through [sherpa-onnx](https://github.com/k2-fsa/sherpa-onnx), on the CPU. Voices are grouped as they come: no names and nothing leaves the laptop. The model (25 MB) downloads on first use to `~/.local/share/whispering/models`, or to `model_dir` from the config (or `WHISPERING_MODEL_DIR`).
- Letters are per run: `spk A` today is not `spk A` tomorrow. Names are not detected (yet); the summary can sometimes tell who is who from how people address each other.
- With labels on, the other side's lines end at shorter pauses (0.6 s instead of 0.8 s), so each line holds one voice. Someone talking for a long time without pausing (or over background music) gets a new line every 10 to 20 seconds, cut between words, and earlier when the voice changes, so the screen keeps scrolling.
- `?` means a stretch too short to recognise (under about 2.5 s for a new voice). `B+C` means two voices ended up in one line, which can still happen when people talk over each other.
- If you know how many people will speak, say so: `--voices 2` (per side) never gives more than two letters. A voice that matches neither goes to the closer one instead of becoming a new person. This helps most when background noise (someone talking near the speaker, a TV) makes one person sound like two.
- On a phone line the same voice varies a lot, so one person can first get two letters. When two letters turn out to be the same voice, whispering merges them from then on and corrects the saved transcript at the end (it prints which letters it merged). A letter heard only once in a long call becomes `?`. The lines already on screen keep the first guess.
- Tested on real voices (a three-person LibriSpeech conversation) and on a real call recording; best with two to four clearly different voices. Similar voices, people talking over each other and very short replies remain hard.

### Testing the speakers branch

Speaker labels are on the `speakers` branch until they have been tested on real calls (it also contains everything from `khmer`):

```sh
curl -fsSL https://raw.githubusercontent.com/jflaflamme/whispering/speakers/install.sh | WHISPERING_BRANCH=speakers sh
whispering --speakers                 # a call
whispering --no-spk --speakers        # a meeting room
```

On a checkout: `git fetch && git checkout speakers && ./whispering.py --speakers`. The first run downloads the speaker model (25 MB) and the sherpa-onnx package.

## Audio next to the transcript

whispering keeps each side's audio next to its transcript, so you can listen back to a passage the transcript got wrong: `2026-10-15_0906.mic.opus` and `.spk.opus`. With `ffmpeg` installed it is compressed to Opus while recording (about 11 MB per hour per side, and Ctrl+C stops at once); without ffmpeg it is saved as WAV (115 MB per hour per side). A run in which nothing was said keeps no audio. The audio is renamed together with the transcript when the summary gives it a topic name.

Turn it off with `--no-audio`, or for good with `keep_audio = off` in `~/.config/whispering/config`. Recordings of other people's voices may need their consent where you are.

## Record now, transcribe later

On battery, or when the GPU is busy or Lemonade is not running, `whispering --later` only records: each side's audio goes to `~/transcripts/YYYY-MM-DD_HHMM.mic.opus` and `.spk.opus` (needs `ffmpeg` for Opus, WAV otherwise), with no transcription, so it uses little power and needs no model. It also writes `YYYY-MM-DD_HHMM.queued.json`, which holds the settings of that run (language per side, `--speakers`, `--voices`, `--pause`, `--threshold`). All the usual options can be given with `--later`; they are applied when the recording is transcribed.

When you are back on power, `whispering --transcribe-queued` transcribes every queued recording in `~/transcripts` (or only the files you name) into the usual `YYYY-MM-DD_HHMM.txt`, with the time of day of each line and both sides in time order, then removes the `.queued.json`. A recording still in progress is skipped, and anything not done when you press Ctrl+C stays queued. A normal live run tells you when recordings are waiting. To have them done without asking, use `--auto-transcribe` (or `auto_transcribe = on` in `~/.config/whispering/config`): at the end of each live run, after the summary question, the waiting recordings are transcribed, unless the laptop is on battery or no engine for them answers.

- English and other Whisper languages go through Lemonade, Khmer through the local Khmer model, speaker letters through the local speaker model, as in a live run.
- With a speech server (`--km-url <server>`, also spelled `--speech-url`), each Khmer or mixed side is sent to it whole instead, and English sides too when Lemonade is not reachable. That server needs one more endpoint than for live use: `POST <server>/jobs?language=km|auto&speakers=0|1&voices=N` with the whole side as raw 16 kHz mono s16le PCM, answering `{"id": ...}`, and `GET <server>/jobs/<id>` answering `{"status": "queued|running|done|failed", "result": {"turns": [{"start": seconds, "speaker": "A", "text": ...}]}}` once done. Seeing the whole recording at once usually tells the voices apart better than live labels. Such a server only has to know the languages you send it: a Khmer and English one will not write French.

## Summary at the end of a call

After Ctrl+C, whispering offers `s = summarise this call, q or Ctrl+C = quit`. With `s`, a local chat model in Lemonade writes a Markdown summary (overview, topics, decisions, action items, open questions), and the transcript and summary are renamed by topic:

```
2026-10-07_1539_stove-pilot.txt
2026-10-07_stove-pilot_summary.md
```

If whispering was restarted during the call, the earlier file (ending less than 20 minutes before) is included. `whispering --summarize <file>` does the same for an existing transcript.

Pick the model once, in `~/.config/whispering/config`:

```
summary_model = <Lemonade model name>
```

or per run with `--summary-model <name>`. Use a model that fits your memory: whispering checks free memory before loading it and refuses if it doesn't fit, and never unloads anything. In our tests on a 22-minute call, large models (Qwen3.6-35B-A3B, about 30 s; Qwen3.8-27B, about 90 s) gave usable drafts, and small ones (1 to 8B) invented facts and people. A GGUF you already have outside Lemonade can be used without downloading it again: `lemonade config set extra_models_dir=/path/to/folder`, then use the `extra.<name>` it lists.

The summary is a draft by a local model: check it before sending. Action items are listed without owners on purpose, because local models often guess wrong about who will do what.

## Khmer

Lemonade's Whisper cannot transcribe Khmer: it answers with invented English, or with mixed scripts when Khmer is forced. For Khmer calls, use:

```sh
whispering --language km
```

This switches both streams to [whisper-turbo-khmer-v9](https://huggingface.co/1morecupofhottea/whisper-turbo-khmer-v9) (MIT), a Khmer fine-tune of Whisper large-v3-turbo. It runs on the CPU in a small helper, `khmer_server.py`, which `whispering` starts on its own and stops when you quit. Nothing leaves the laptop. Lemonade is not used in this mode.

- **The model comes from a local folder.** whispering looks in `~/.local/share/whispering/whisper-turbo-khmer-v9`, or the folder given with `--km-model <folder>` or `WHISPERING_KM_MODEL`. It does not download the model: since 27 Nov 2026 its Hugging Face page no longer serves downloads, so it has to be obtained separately, and we do not host it. If the folder is missing, whispering stops and names the folder it looked in.
- **First run:** installs PyTorch for the CPU (about 1 GB), so allow a few minutes. Later starts take a few seconds.
- **Lines:** `whispering` cuts the audio at pauses (0.8 s, change with `--pause`) and sends each piece to the model. There is no live grey preview in this mode; the footer shows `(speaking…)` and `(transcribing…)` instead. Pieces with no voice are dropped, so silence does not produce text.
- **Accuracy:** on 100 random clips of the FLEURS Khmer test set, about **13% of characters wrong**, against 90 to 102% for Lemonade's Whisper. FLEURS is clearly read speech; real calls (fillers, overlapping voices, phone audio) come out noticeably worse, and names and English words inside Khmer speech are often mangled.
- **Speed:** about 4 to 5 times faster than real time on a Ryzen AI Max laptop (16 cores). Slower CPUs may fall behind on long calls; `--threads N` on `khmer_server.py` sets the core count.
- **One language per side:** each side uses one engine for the whole run. When you speak English and the other side speaks Khmer, use `whispering --spk-language km` (your mic stays on Lemonade's Whisper). `--mic-language km` does the opposite, and `--language km` makes both sides Khmer. With `km`, English words come out in Khmer letters.
- **Optional, a speech server (`--km-url`):** `--km-url <server>` (or `WHISPERING_KM_URL`) sends the Khmer pieces to a speech server instead of the built-in engine, for example one with a GPU. It is not a standard API, so the server has to answer exactly this: `GET <server>/` with a JSON status (`200`, optionally `{"error": ...}`), and `POST <server>/transcribe?language=km|auto` with the piece as raw 16 kHz mono s16le PCM in the body, answering `{"text": ...}`. You don't need one for `--language km`.
- **Khmer and English on one side (`mixed`):** `--language mixed --km-url <server>` (also per side) sends `language=auto`, and lets a server that can tell the two apart check each piece: English pieces are written by Whisper, Khmer ones by the Khmer model. It needs such a server, because the built-in engine has no language check; a server that only does Khmer gives Khmer for everything. The choice is per piece, so a sentence that switches language halfway still comes out in one of the two, and short pieces (a second or two) are more often guessed wrong.

Khmer support is on the `khmer` branch until it has been tested.

## Stop invented text in silence (recommended)

Lemonade decides "someone is speaking" by volume alone, so background noise reaches Whisper, which then invents lines such as "Thank you.". Turning on whisper.cpp's Silero voice detector fixes this: clips with no voice are skipped. It is a Lemonade server setting, so it applies to every app using Lemonade's Whisper.

```sh
D=/var/lib/lemonade/whisper-vad
sudo mkdir -p $D
sudo curl -fsSL -o $D/ggml-silero-v6.2.0.bin https://huggingface.co/ggml-org/whisper-vad/resolve/main/ggml-silero-v6.2.0.bin
sudo chown -R lemonade: $D
lemonade config set whispercpp.args="--vad --vad-model $D/ggml-silero-v6.2.0.bin --suppress-nst"
# reload Whisper so the setting takes effect
curl -s localhost:13305/api/v1/unload -H 'Content-Type: application/json' -d '{"model_name":"Whisper-Large-v3-Turbo"}'
```

`/var/lib/lemonade` is the home of the `lemonade` service user on the PPA install; the model file just has to be readable by that user. Check it took effect with `pgrep -af whisper-server` (the line should include `--vad`) after the next transcription starts.


- Without the Silero setting above, Whisper invents text such as "Thank you." when a source is silent, mostly on `mic`.
- There is no echo cancellation: use headphones, or the other side will also appear under `mic`.
- Everyone on the far end shares the `spk` label.

## Troubleshooting

- **`Lemonade not reachable`:** the server isn't running. Try `sudo systemctl restart lemond`, then `lemonade status`.
- **Model missing:** `lemonade pull Whisper-Large-v3-Turbo`.
- **Runs but no text:** check `whispering --list` shows the sources you expect, and that your mic isn't muted (`wpctl status`).
