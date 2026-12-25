### Hi, I'm Seungwoo Kim (Jason) 👋

I make large language models run on the computers people already have. Before that, zero-knowledge proofs.

**Now: Turbo Bean**, an inference engine written from scratch in Rust and Metal, and **Jelly**, a macOS menu bar assistant that runs on it. It answers with a 35B model on a 16 GB MacBook Air. *Public release coming soon.*

**LLM inference on Intel GPUs**

- **OpenVINO**: [skip needless padding for 2-4 row int4 layers](https://github.com/openvinotoolkit/openvino/pull/38795) *(merged)*
- **OpenVINO**: [found why attention was slow in speculative decoding and proposed a dedicated path for it](https://github.com/openvinotoolkit/openvino/issues/38153), which the maintainers added in [#38493](https://github.com/openvinotoolkit/openvino/pull/38493): 75 → 17 ms at 32k context *(merged)*
- **OpenVINO / oneDNN**: [found wrong int4 results in large output layers](https://github.com/openvinotoolkit/openvino/issues/38640), since [fixed in oneDNN](https://github.com/uxlfoundation/oneDNN/pull/6192)
- **oneDNN**: [2-4 row u4 kernels for XeHPG](https://github.com/uxlfoundation/oneDNN/pull/6235) *(in review)*

**Zero-knowledge proofs**

- **zkMarket: Ensuring Fairness and Privacy in Decentralized Data Exchange**, SRDS 2025, co-author ([paper](https://eprint.iacr.org/2024/1775), [DOI](https://doi.org/10.1109/SRDS69199.2025.00030))
- Proof circuits in [Rust (arkworks)](https://github.com/jason11489/react-native-rs), called from an iPhone app, and in [Go (gnark)](https://github.com/jason11489/gnark)

**Also**

- [character-voice-chat](https://github.com/jason11489/character-voice-chat): talk with a 3D character *(made by two)*
- [ASL fingerspelling](https://github.com/jason11489/-asl-fingerspelling): reads the sign alphabet from a webcam on a Raspberry Pi 5
