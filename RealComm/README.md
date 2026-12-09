# RealComm project page

Academic project page at https://wwwwwli.github.io/RealComm/.

This directory is self-contained HTML/CSS/JavaScript. The homepage Jekyll build copies its HTML, figure, PDF, and audio assets as static files. No extra workflow or root-level Pages setting is required.

The page presents results from the [December 2026 manuscript](downloads/RealComm.pdf), with [supplementary material](downloads/RealComm-supplement.pdf). The [October 2026 arXiv preprint (v1)](https://arxiv.org/abs/2610.27459v1) predates the gated-adaptation method. [RealCommBench on Hugging Face](https://huggingface.co/datasets/wli3221134/RealComm) provides access to 23,520 mobile-call recordings and their 560 digital references under the benchmark’s non-commercial terms. The 16 source examples cover English and Mandarin, bona fide speech and seven TTS systems, and eight directed device routes. Each example provides a digital reference and three same-source call configurations. Four examples also provide matched denoising off/on comparisons (76 WAV files in total). All WAV bytes match the frozen manifest; selection uses no detector scores.

To preview locally, serve this directory using any static HTTP server.
