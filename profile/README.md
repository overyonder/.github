# [over|yonder](https://over-yonder.tech/)

We’re an engineering studio in Sydney. We build software for people with big collections and help teams find out where their programs spend their time.

## Built for Archivist

[![Built for Archivist · Skjár, Hashr and Kambr](family.png)](https://archivist.over-yonder.tech/tools?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-banner)

[Archivist](https://archivist.over-yonder.tech/?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-product) is our game launcher. We built two Odin libraries and a SIMD compiler while working on Archivist. Each works on its own.

### [Skjár](https://github.com/overyonder/skjar)

An immediate-mode GUI toolkit for Odin. Skjár lays out controls in one pass and batches the drawing commands for Vulkan. You can also import `skjar/headless` on its own for layout, input and scrolling with your own renderer.

[Try the theme browser](https://skjar.dev/themes/) · [Build a window in Odin](https://skjar.dev/tutorial/) · [How the renderer works](https://archivist.over-yonder.tech/vulkan-and-odin?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-renderer#raw-vulkan)

### [Hashr](https://github.com/overyonder/hashr)

An Odin library that computes any combination of CRC-32 (IEEE), MD5, SHA-1 and SHA-256 over a buffer or stream in one pass. On supported x86-64 CPUs, Hashr uses a loop compiled by Kambr to calculate all four on one thread. You only need Odin to build it.

[Hash your first file](https://github.com/overyonder/hashr#hashing-in-chunks) · [Compare two CPUs](https://archivist.over-yonder.tech/hashing?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-benchmarks#cpu-benchmark)

### [Kambr](https://github.com/overyonder/kambr)

A programming language and compiler that does for speed what Rust does for safety. It guarantees that vector operations compile to SIMD instructions or the build fails. Explicit `slow {}` blocks mark scalar code that the x86 scheduler can interleave with vector work.

[Try the playground](https://kambr.over-yonder.tech/docs/playground/#lesson-13) · [Run the four-checksum benchmark](https://github.com/overyonder/kambr/tree/main/demo/hashr) · [Install the Tree-sitter grammar](https://github.com/overyonder/tree-sitter-kambr)

---

[Try all three tools](https://archivist.over-yonder.tech/tools?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-footer) · [Browse the three repositories](https://github.com/search?q=org%3Aoveryonder+topic%3Aarchivist-tools&type=repositories)
