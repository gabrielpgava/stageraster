# StageRaster

**Live visuals, simplified.**

StageRaster is a planned GPU-accelerated media server for live events, LED walls, projection mapping and real-time procedural visuals, developed by **Ideal Opposite**.

> Status: design and pre-development. There is no runnable application yet.

## Product direction

- Play institutional MP4/H.264 videos directly, without mandatory transcoding.
- Make LED and projector mapping precise and fast.
- Keep a familiar clip/layer/deck workflow with fewer controls and contextual editing.
- Integrate live video inputs (NDI, Spout and capture devices), including automatic fallback to lower layers on black or signal loss.
- Generate customizable backgrounds on the GPU.
- Prioritize uninterrupted outputs, offline operation, audio sync and operator safety.

Windows x64 is the proposed first production target. Rust is the core language; graphics, media and UI library choices are subject to an initial hardware proof of concept. No performance claims have been verified.

## Documentation (Portuguese)

- [Product vision and scope](docs/PRODUCT.md)
- [Architecture and engineering decisions](docs/ARCHITECTURE.md)
- [Operator UX and mapping](docs/UX.md)
- [Implementation roadmap and dependencies](docs/ROADMAP.md)
- [OpenSpec change backlog](docs/CHANGE-BACKLOG.md)
- [Validation and field testing](docs/VALIDATION.md)
- [Development and contribution workflow](CONTRIBUTING.md)
- [Agent instructions](AGENTS.md)
- [OpenSpec workflow](openspec/README.md)
- [Third-party licensing and distribution](docs/LICENSING.md)

## License

Open-source release is the intention. The project's license has not been selected by the maintainer yet; public visibility alone does not grant an open-source license. No third-party SDK redistribution is authorized by this document.

Developed by **Ideal Opposite**. This is an independent project, not affiliated with Resolume.
