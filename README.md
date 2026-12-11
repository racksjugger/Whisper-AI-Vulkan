# Whisper AI Vulkan

An unofficial Windows build of [whisper.cpp](https://github.com/ggml-org/whisper.cpp) with its Vulkan backend, made for the Learn to Code extension for VS Code. With Vulkan, Whisper can turn speech into text on NVIDIA, AMD and Intel graphics cards. On a PC without a usable graphics card, it runs on the processor instead.

whisper.cpp's own Windows downloads run on the processor or on NVIDIA cards (CUDA). This repo builds the Vulkan version from whisper.cpp's official source. It isn't affiliated with the whisper.cpp project.

## Download

Open [Releases](../../releases) and download `whisper-<version>-vulkan-win-x64.zip`. Each release lists the zip's SHA-256 checksum, and `SHA256SUMS.txt` has it too. To check a download in PowerShell:

```powershell
(Get-FileHash .\whisper-v1.9.5-vulkan-win-x64.zip -Algorithm SHA256).Hash
```

Unzip it and run `whisper-cli.exe`. You'll also need a model, such as [ggml-large-v3-turbo-q5_0.bin](https://huggingface.co/ggerganov/whisper.cpp/blob/main/ggml-large-v3-turbo-q5_0.bin) from whisper.cpp's model page. To run on the processor even when there's a graphics card, add `-ng`.

## How it's built

- GitHub Actions builds every release with [build.yml](.github/workflows/build.yml), from whisper.cpp's official source at an exact commit. Each release links to the run that built it, so anyone can read the build log.
- The settings are those of whisper.cpp's own Windows release, plus Vulkan.
- The zip includes the Microsoft Visual C++ runtime files, so nothing else needs installing. Graphics drivers provide Vulkan. Without it, Whisper uses the processor.
- Before publishing, the build checks that the zip has every file the program needs, and transcribes whisper.cpp's sample recording.
- The workflow runs only when someone starts it by hand. Each run makes a new release, and existing releases are never changed.

## Building a new version

Actions → Build → Run workflow. Enter the whisper.cpp release tag, and the commit it should point to.

## Licenses

- whisper.cpp: MIT License, included in the zip as `LICENSE-whisper.cpp.txt`.
- The Visual C++ runtime files are redistributed under Microsoft's Visual Studio license terms.
- This repo's own files: MIT License ([LICENSE](LICENSE)).
