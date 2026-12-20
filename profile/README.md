[![Archivist open source · Skjár, Hashr and Kambr](family.png)](https://archivist.over-yonder.tech/tools?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-banner)

We built these tools while optimising [Archivist](https://archivist.over-yonder.tech/?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-product), our game launcher. Both libraries work on their own in Odin.

### [Skjár](https://github.com/rakelang/skjar) draws the library

Try the [theme browser](https://skjar.dev/themes/) and drag the scrollbar to the millionth row. Skjár lays out the controls in one pass and draws a window in one Vulkan call. Bring your own renderer and use just the layout and input code with `skjar/headless`.

[Build a window in Odin](https://skjar.dev/tutorial/) · [How the renderer works](https://archivist.over-yonder.tech/vulkan-and-odin?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-renderer#raw-vulkan)

### [Hashr](https://github.com/rakelang/hashr) identifies each file

One catalogue wants an MD5. Another wants a SHA-1. Give Hashr the bytes as you unpack a disc image and it can calculate both, along with CRC32 and SHA-256, in one pass.

[Hash your first file](https://github.com/rakelang/hashr#hashing-in-chunks) · [Compare two CPUs](https://archivist.over-yonder.tech/hashing?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-benchmarks#cpu-benchmark)

### [Kambr](https://github.com/rakelang/kambr) compiles SIMD kernels

What can a CPU do while a step in MD5 waits for the previous result? We wrote the four-checksum loop in Kambr to find out. Interleaving independent scalar and vector instructions cut median CPU time from 97.1 to 76.0 ms for 64 MiB on one Ryzen 7 5800X3D thread.

[Try both schedules](https://kambr.over-yonder.tech/docs/playground/#lesson-13) · [Run the benchmark](https://github.com/rakelang/kambr/tree/main/demo/hashr) · [Install the grammar](https://github.com/rakelang/tree-sitter-kambr)

---

[The tools behind Archivist](https://archivist.over-yonder.tech/tools?utm_source=github&utm_medium=organic-social&utm_campaign=archivist-tools&utm_content=org-footer) by [over|yonder](https://over-yonder.tech/)
