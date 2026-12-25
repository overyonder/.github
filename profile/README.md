# [over|yonder](https://over-yonder.tech/)

We’re an engineering studio in Sydney. We build software for people with big collections and help teams find out where their programs spend their time.

[Join us on Discord](https://discord.gg/v26xkGUBwX) to talk about our projects or ask a question about Spacetime to Software.

## Built for Archivist

[![Built for Archivist · Skjár, Hæshr and Kambr](family.png)](https://archivist.over-yonder.tech/tools?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-banner)

[Archivist](https://archivist.over-yonder.tech/?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-product) is our game launcher. We built Skjár to draw the interface, Hæshr to identify games and Kambr to compile Hæshr’s four-checksum loop.

### [Skjár](https://github.com/overyonder/skjar)

Skjár is a native desktop GUI toolkit for Odin. We limit the widget set to controls that fit in one layout pass and one Vulkan draw call. Widgets and layout allocate no memory per frame. You can also import `skjar/headless` for layout, input and scrolling with your own renderer.

[Try the theme browser](https://skjar.dev/themes/) · [Build a window in Odin](https://skjar.dev/tutorial/) · [How the renderer works](https://archivist.over-yonder.tech/vulkan-and-odin?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-renderer#raw-vulkan)

### [Hæshr](https://github.com/overyonder/haeshr)

Hæshr calculates CRC32, MD5, SHA-1 and SHA-256 in one pass over a file or stream. On supported x86-64 CPUs, one thread runs all four calculations in a [Kambr loop](https://github.com/overyonder/kambr/blob/83bbb1f97c08406efec4345e4981a8efe65d7ab7/demo/haeshr/haeshr.kambr). Hæshr ships the compiled instructions, so you only need Odin to build it.

[Hash your first file](https://github.com/overyonder/haeshr#hashing-in-chunks) · [Compare the implementations](https://archivist.over-yonder.tech/hashing?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-benchmarks#cpu-benchmark)

### [Kambr](https://github.com/overyonder/kambr)

A programming language and compiler that does for speed what Rust does for safety. It guarantees that vector operations compile to SIMD instructions or the build fails. Explicit `slow {}` blocks mark scalar code that the x86 scheduler can interleave with vector work.

[Try the playground](https://kambr-lang.org/docs/playground/#lesson-13) · [Run the four-checksum benchmark](https://github.com/overyonder/kambr/tree/main/demo/haeshr) · [Install the Tree-sitter grammar](https://github.com/overyonder/tree-sitter-kambr)

---

[Try all three tools](https://archivist.over-yonder.tech/tools?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-footer) · [Browse the three repositories](https://github.com/search?q=org%3Aoveryonder+topic%3Aarchivist-tools&type=repositories) · [r/ArchivistLauncher](https://www.reddit.com/r/ArchivistLauncher/)
