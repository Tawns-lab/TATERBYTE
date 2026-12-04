# TATERBYTE

TATERBYTE is intended to be an audio-first, stateful conversational runtime.

## Current repository state

The repository currently contains architecture/doctrine documentation only. It does **not** yet contain an executable capture service, orchestrator, turn detector, transcription worker, or TTS runtime.

The earlier prototype description used a fixed five-second microphone capture followed by STT text-file handoff. That is a prototype pipeline description, not the production contract.

## Production direction

Audio is the canonical conversation input and record. Transcription is a derived artifact; it is not a mandatory first-read gateway.

The production pipeline is specified in [Audio-First Runtime Contract](docs/architecture/AUDIO_FIRST_RUNTIME_CONTRACT.md). It defines:
- timestamped audio-event capture and immutable source retention;
- live waveform-based turn detection;
- audio-native perception/response independent of transcript completion;
- asynchronous, versioned transcript derivation;
- evidence-bound action authorization;
- twelve acceptance tests and deployment constraints for Smart Turn and Nemotron.

## Doctrine

See [Self-Regulated Inversion Perception](docs/doctrine/SELF-REGULATED-INVERSION-PERCEPTION.md) for the interpretation and evidence discipline governing the runtime.

## Implementation status

Architecture contract committed on branch `production/audio-first-runtime-contract`. Runtime implementation and acceptance-test execution remain outstanding; no production capability is claimed by the documentation commit alone.
