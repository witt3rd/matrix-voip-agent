# Aeon — local voice/video AI deployment (operational runbook)

Operational doc for the running Aeon deployment. The *analysis* of AEON-as-prior-art
is in `~/src/witt3rd/continuum/docs/research/aeon.md`; this is "how do I restart it."

> **What Aeon is:** the AEON baseline brain (Qwen3.6-27B AEON-Ultimate) wired into a
> Matrix voice/video agent. Request→response, voice-only. NOT Continuum — it is the
> control condition Continuum is designed against. Donald calls it from Element Classic
> on Android.

## Topology

```
gb10 (DGX Spark / GB10, 128 GB) — docker bridge "aeon-stack"
   :8000  LLM   ghcr.io/aeon-7/vllm-aeon-ultimate-dflash:qwen36-v3  (Qwen3.6-27B + DFlash)
   :8001  ASR   ghcr.io/aeon-7/qwen3-asr-server:latest
   :8002  TTS   ghcr.io/aeon-7/qwen3-tts-server:latest  (legacy, kept, unused by agent)
   :8023  TTS   martinb78/faster-qwen3-tts-dgx-spark:latest-streaming (STREAMING + .pt clones — ACTIVE)

roger (this host)
   ~/src/witt3rd/aeon/matrix-voip-agent/   ← this repo (witt3rd fork, witt3rd/pipewire-patches)
   systemd user service: aeon-voip.service
   ~/dendrite/          docker compose: Dendrite :8008 + Postgres
   tailscale serve      https://roger.taild2070b.ts.net:8448 → dendrite (tailnet-only)
   gb10:~/tts-config/   dgx-spark-faster-qwen3-tts config (witt3rd fork, witt3rd/pt-voice-support)
   gb10:~/tts-voices/   clone reference audio clips: <name>.wav + <name>.reference.txt
   gb10:~/tts-config/pt_voices/  precomputed .pt voices (Animus format, loaded directly)

phone (Element Classic, @donald) ─Tailscale WebRTC (no TURN)─▶ roger voip-agent ─tailnet─▶ gb10
```

Matrix accounts: `@donald:roger.taild2070b.ts.net` (admin), `@aeon:...` (bot).
Secrets: `~/dendrite/config/.pgpw`, `.regsecret`, `.donald_pw`, `.aeon_pw`, `.aeon_token`.
HF token: `~/.cache/huggingface/token` on gb10 (for gated DFlash drafter).

## Durability (self-healing)

The voip-agent runs as a **systemd user service** (`aeon-voip.service`, linger enabled —
survives logout + reboot, auto-restarts on crash). The gb10 containers use
`restart=unless-stopped`. The whole stack is self-healing.

```bash
systemctl --user status aeon-voip      # state
systemctl --user restart aeon-voip     # restart
journalctl --user -u aeon-voip -f      # live logs (also agent.log in this dir)
```

## Restart procedures

**Voip-agent:**
```bash
systemctl --user restart aeon-voip
grep "Connected as @aeon" agent.log | tail -1
```

**Homeserver:**
```bash
cd ~/dendrite && docker compose restart dendrite
curl -s http://127.0.0.1:8008/_matrix/client/versions
```

**Streaming TTS (e.g. after adding a voice):**
```bash
ssh gb10 'sudo docker restart faster-qwen3-tts-streaming'
ssh gb10 'curl -s http://localhost:8023/v1/audio/voices'
```

**LLM brain (~10 min boot — weights + CUDA-graph compile):**
```bash
# All 3 doc-bug fixes applied. HF_TOKEN at ~/.cache/huggingface/token on gb10.
ssh gb10 'sudo docker rm -f qwen36-aeon-xs; sudo docker run -d --name qwen36-aeon-xs \
  --runtime nvidia --network aeon-stack -p 8000:8000 --shm-size=4gb \
  --restart unless-stopped \
  -v ${HOME}/.cache/huggingface:/root/.cache/huggingface \
  -e NVIDIA_VISIBLE_DEVICES=all -e HF_HOME=/root/.cache/huggingface \
  -e ENABLE_NVFP4_SM100=0 -e VLLM_NVFP4_GEMM_BACKEND=flashinfer-cutlass \
  -e VLLM_USE_FLASHINFER_MOE_FP4=0 -e VLLM_USE_FLASHINFER_SAMPLER=1 \
  ghcr.io/aeon-7/vllm-aeon-ultimate-dflash:qwen36-v3 \
  vllm serve AEON-7/Qwen3.6-27B-AEON-Ultimate-Uncensored-Multimodal-NVFP4-MTP-XS \
    --served-model-name qwen36-ultimate-xs --host 0.0.0.0 --port 8000 \
    --quantization modelopt --gpu-memory-utilization 0.75 \
    --max-model-len 32768 --max-num-batched-tokens 32768 \
    --enable-auto-tool-choice --tool-call-parser qwen3_coder \
    --reasoning-parser qwen3 \
    --speculative-config "{\"method\":\"dflash\",\"model\":\"z-lab/Qwen3.6-27B-DFlash\",\"num_speculative_tokens\":15}" \
    --trust-remote-code'
```

## Add a cloned voice (WAV reference path)

```bash
# 1. produce a 10-30s clean single-speaker 24kHz mono WAV
ffmpeg -y -ss <start> -t 22 -i source.mp3 -ar 24000 -ac 1 \
  -af "highpass=f=80,lowpass=f=8000,dynaudnorm" /tmp/<name>.wav
# 2. transcribe with gb10 ASR
curl -s http://gb10:8001/v1/audio/transcriptions \
  -F "file=@/tmp/<name>.wav" -F "model=qwen3-asr"
echo "<transcript>" > /tmp/<name>.reference.txt
# 3. install
scp /tmp/<name>.{wav,reference.txt} gb10:~/tts-voices/
ssh gb10 'sudo docker restart faster-qwen3-tts-streaming'
# 4. set voice in .env: VOXTRAL_VOICE=<name>, restart agent
```

## Add a precomputed .pt voice (Animus format — bit-exact, no round-trip)

Any Animus voice (.pt file from ~/animus/substrate/voices/) transfers directly:

```bash
scp /home/dt/animus/substrate/voices/<NAME>.pt gb10:~/tts-config/pt_voices/<name>.pt
ssh gb10 'sudo docker restart faster-qwen3-tts-streaming'
# verify it registered:
ssh gb10 'curl -s http://localhost:8023/v1/audio/voices'
# set in .env: VOXTRAL_VOICE=<name>  VOXTRAL_TTS_MODE=voice_clone
systemctl --user restart aeon-voip
```

Current voices: `EN_M_WilliamNeural`, `EN_F_NatashaNeural`, `mckenna`, `K` (Cookie/Kelly).
Active voice: `K`.

## Call it

1. **Element Classic** (`im.vector.app`) on Android — NOT Element X.
2. Homeserver: `https://roger.taild2070b.ts.net:8448`, user `donald`.
3. Password: `cat ~/dendrite/config/.donald_pw` on roger.
4. Open the "Aeon" room → tap the **call button** (not text — voice/video only).
5. Phone must be on the tailnet (`donald-phone` already is).

## Patches in this fork (vs upstream AEON-7/matrix-voip-agent)

Branch `witt3rd/pipewire-patches` (commit d0f3c2c) contains three fixes filed as
upstream issue #2 (forge-witt3rd):

1. **`--raw` flag** on all `pw-play`/`pw-record` stdin spawns — PipeWire 1.6.x needs it
   (without it, libsndfile rejects headerless PCM → dead audio).
2. **Pre-roll jitter buffer** in `playToTTS()` — streaming PCM direct-pipe underruns
   pw-play between bursts → crackle. Buffer ~400ms then stream. Tunable via
   `VOXTRAL_PREROLL_MS`.
3. **STT teardown guard** — old code called `disconnect()` unconditionally (OpenAI
   realtime backend only); Omni ASR has `stop()`. Throw aborted hangup cleanup →
   `activeCalls` stuck at 1 → user-busy lockout. Now duck-typed + try/catch.

## TTS fork patches (witt3rd/dgx-spark-faster-qwen3-tts, branch witt3rd/pt-voice-support)

`config/run_server.py` extended to support `.pt` voices directly:
- Scans `/config/pt_voices/*.pt` at startup
- Monkey-patches `FasterQwen3TTS.generate_voice_clone_streaming` +
  `generate_voice_clone`: if `ref_audio` ends with `.pt`, loads it into
  `VoiceClonePromptItem` list and passes as `voice_clone_prompt=`
- Same `qwen_tts` engine on both sides — bit-exact transfer, no re-encoding

## TODO

- [ ] Open PRs from both forks upstream.
- [ ] Consider retiring the legacy :8002 TTS container (unused; :8023 is active).
