# Audio-First Runtime Contract

**Status:** Production architecture contract; implementation not yet present in this repository  
**Repository:** `Tawns-lab/TATERBYTE`  
**Branch:** `production/audio-first-runtime-contract`

## 1. Governing data rule

Audio is the primary conversation record. A transcript is a derived representation produced from audio after capture; it is not a mandatory first-read input and must never become the canonical source merely because it is easier for downstream systems to consume.

Canonical relationship:

```text
AUDIO EVENT (canonical)
  ├── live audio perception / response
  ├── turn-boundary analysis
  ├── speaker and timing observations
  └── asynchronous transcript derivation
         ├── searchable text
         ├── word timestamps
         ├── speaker labels
         └── corrected/readable renderings
```

The original audio is immutable. Derived transcripts, translations, summaries, speaker labels, and extracted intents are separate artifacts linked to the same audio-event identifier and versioned independently.

## 2. Runtime pipeline

### A. Capture and event registration

1. Capture microphone or transport audio continuously while the session is active; do not force fixed five-second recordings as the conversation unit.
2. Preserve source sample rate, channel count, codec, capture device/transport, chunk sequence, and capture timestamps.
3. Register an audio event before downstream interpretation. Assign a stable event ID and content hash.
4. Keep event time, observation time, ingestion time, and model-processing time separate. Preserve each timestamp's clock basis, precision, and source.
5. Buffer enough pre-roll to retain speech onset. Do not discard pauses, overlap, interruptions, or non-speech audio from the canonical recording.

### B. Live speech and turn control

1. Use voice activity detection to locate speech activity, not to decide by itself that a thought is complete.
2. Use semantic turn detection on the waveform to decide whether the speaker has completed the turn.
3. Treat a pause as evidence for turn analysis, not as proof of completion.
4. Permit continuation, interruption, barge-in, and multi-part utterances without forcing premature transcript finalization.
5. Keep the live interaction path audio-native. Do not block live understanding or response on a completed transcript.

**Candidate turn detector:** Pipecat Smart Turn v3.x. Its model card describes waveform-based turn completion, not transcript-based completion. The published model is approximately 8M parameters with an approximately 8–9 MB quantized ONNX CPU artifact; it accepts 16 kHz mono PCM and up to eight seconds of current-turn audio. Use VAD to identify pauses, then evaluate the most recent turn audio. A rolling window is required for longer turns. The classifier's incomplete result must remain revisable while the configured silence fallback runs.

### C. Audio understanding and response

The runtime must be able to route the captured audio event to an audio-capable reasoning/perception path without first converting it into text. The audio path must preserve prosody, timing, interruptions, speaker overlap, emphasis, and non-verbal information where supported.

The response path must not confuse:
- audio capture with transcription;
- transcription with semantic interpretation;
- semantic interpretation with authorization;
- a proposed action with an executed action.

### D. Transcript derivation

Transcription runs as a derivative processing job after audio capture/turn commitment, or concurrently as a non-blocking sidecar. It must not gate audio-first understanding.

Store at least:
- source audio event ID and content hash;
- transcription model, exact model revision, runtime, and decoding settings;
- requested rendering mode (verbatim, readable, translation, speaker-attributed, etc.);
- language identification and confidence where available;
- word/segment timestamps and speaker tags where supported;
- transcript version, creation time, and any human correction lineage;
- alignment/error metadata and uncertainty.

Never overwrite the source audio or silently replace an earlier transcript. Speaker tags identify distinct voices within a recording; they do not establish a real-world person's identity.

## 3. Model roles and deployment constraints

### Smart Turn v3.x — live turn-boundary classifier

Use for semantic turn completion, paired with a conventional VAD. It is a small waveform classifier and is a realistic local CPU candidate. Keep its role narrow: turn completeness, not speech recognition, speaker identity, or intent authorization.

### NVIDIA Nemotron 3.5 Transcribe 30B-A4B — offline audio-derived processing

Use as a candidate for asynchronous rich transcription and audio understanding, not as the live streaming endpoint. The published model card describes:
- 40-language transcription support;
- verbatim/readable, contextual, and speaker-attributed transcription;
- optional word timestamps and diarization metadata;
- speech translation, language identification, and audio question answering;
- 16 kHz mono float32 PCM input and recordings up to one hour;
- offline processing; internal 30-second feature chunks are not a real-time streaming guarantee;
- approximately 34B total parameters and 4.3B active parameters including the audio encoder;
- BF16 reference deployment profile of one H100 80 GB; quantized variants have their own hardware requirements.

**Deployment conclusion:** do not assign the BF16 Nemotron checkpoint to the user's Ryzen 5 5600 / 16 GB RAM desktop as a local production service. That machine's stated memory budget does not satisfy the published reference deployment profile. Treat local deployment as unverified until an exact compatible quantized build, accelerator, memory footprint, and measured latency are demonstrated. A remote/offline worker is a separate deployment option and must not silently become a mandatory dependency.

## 4. State and evidence contract

Each turn is a stateful event, not a text string. Minimum logical record:

```json
{
  "event_id": "stable-id",
  "session_id": "stable-session-id",
  "event_type": "audio_input",
  "source": {
    "transport": "microphone-or-call",
    "sample_rate_hz": 16000,
    "channels": 1,
    "codec": "pcm",
    "content_hash": "sha256:..."
  },
  "time": {
    "event_time": "...",
    "observation_time": "...",
    "ingestion_time": "...",
    "model_time": "..."
  },
  "turn": {
    "state": "open|candidate_complete|committed|interrupted",
    "detector": "smart-turn-version",
    "decision_evidence": []
  },
  "derivatives": {
    "transcript_ids": [],
    "speaker_segments": [],
    "understanding_artifact_ids": []
  }
}
```

This is a logical contract, not a claim that these fields currently exist in the repository.

Action execution remains behind the registered action map and the evidence/authority gate:

```text
registered action
AND policy pass
AND authorization
AND consent
AND identity/target match
AND freshness
AND nonce/replay protection
AND safety pass
```

A transcript may contribute evidence to intent resolution, but transcript text alone cannot authorize a consequential action. The audio event, session state, operator authority, and action-specific evidence must remain linked.

## 5. Required behavior

- Audio-only input is valid even when no transcript exists.
- A transcript arriving late must enrich the existing event, not create a second conversation.
- Transcript corrections must not mutate the original audio or erase prior transcript versions.
- An incomplete utterance must remain open across natural pauses when semantic turn analysis says it is incomplete.
- A user interruption must stop or supersede the current response according to session policy.
- Overlapping speakers must not be flattened into a false single-speaker transcript.
- Network or transcription-worker failure must not destroy the audio event; queue derivative processing and continue where the live audio path permits.
- The system must expose whether an output came from direct audio perception, transcript-derived interpretation, or both.
- No status may be promoted from READY to EXECUTED to VERIFIED without the corresponding evidence.

## 6. Acceptance tests

| ID | Scenario | Required result |
|---|---|---|
| AF-01 | Audio arrives with no transcript | Audio event is accepted and processed; no text prerequisite |
| AF-02 | Transcript worker is unavailable | Audio remains canonical and durable; derivative job is queued or marked degraded |
| AF-03 | Short pause inside an unfinished sentence | Turn remains open when semantic detector classifies it incomplete |
| AF-04 | Speaker completes a thought | Turn commits only after semantic completion decision or explicit fallback |
| AF-05 | User interrupts assistant speech | Barge-in is detected and current output is interrupted per policy |
| AF-06 | Transcript arrives after response | It attaches to the original event; no duplicate turn is created |
| AF-07 | Transcript differs from audio-derived interpretation | Discrepancy is recorded; neither source is silently overwritten |
| AF-08 | Two voices overlap | Separate speaker segments/timing are retained where model capability permits |
| AF-09 | Replay of an old action-bearing audio event | Nonce/freshness gate rejects duplicate execution |
| AF-10 | Device clock differs from server clock | Event, observation, ingestion, and model timestamps remain distinct |
| AF-11 | Audio exceeds Smart Turn's eight-second input window | Rolling-window strategy preserves the relevant current-turn context |
| AF-12 | Audio is processed by Nemotron | It runs as offline/async work; no real-time streaming claim is made |

## 7. Implementation order

1. Replace fixed five-second file capture as the conversation abstraction with timestamped audio-event capture.
2. Add event IDs, immutable audio storage, content hashes, and separate timestamp fields.
3. Add VAD plus Smart Turn semantic completion; make turn state explicit.
4. Connect the live audio-native perception/response path independently of transcript completion.
5. Add an asynchronous transcription worker and versioned transcript artifacts.
6. Add event-to-derivative lineage and action-gate evidence binding.
7. Run AF-01 through AF-12 and publish machine-readable test results.

## 8. Repository audit at contract creation

The `main` branch tree was inspected before this document was written. It contained:
- `README.md` — a five-second microphone capture → STT text file → GPT runtime → TTS summary;
- `docs/doctrine/SELF-REGULATED-INVERSION-PERCEPTION.md`;
- `LICENSE`.

No executable capture service, orchestration runtime, VAD/turn detector, transcription worker, tests, or deployment configuration was present in the inspected tree. Therefore this commit adds a production contract and acceptance suite, not a claim that the runtime has been implemented.

## 9. Source references

- NVIDIA Nemotron 3.5 Transcribe model card: https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Transcribe-30B-A4B
- NVIDIA Nemotron 3.5 Transcribe technical overview: https://research.nvidia.com/labs/nemotron/NVIDIA-Nemotron-3.5-Transcribe/
- Pipecat Smart Turn v3 model card: https://huggingface.co/pipecat-ai/smart-turn-v3
- Pipecat Smart Turn overview: https://docs.pipecat.ai/server/utilities/smart-turn/smart-turn-overview
