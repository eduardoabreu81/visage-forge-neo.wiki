# Changelog

See also the [releases](https://github.com/eduardoabreu81/visage-forge-neo/releases).

## v0.6.2 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.6.1 - Quieter reForge Console

- **No "not verified with third-party scripts" notice for Visage on reForge** - reForge named it on every generation of a family it has not verified; Visage works on the finished picture and refines with the loaded checkpoint, so it runs the same on every model
- Forge Neo works as before

## v0.6.0 - Runs On reForge

- **Works on reForge** - face swap, restore and refine in txt2img and through the API now work on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Gradio 6), with the onnxruntime reForge already has and the models folder of your choice (**Settings → Visage → Models folder**, so a Forge Neo install can share its models)
- **Refine no longer fails silently on reForge** - the refine pass came out as the plain swap there; it now blends the new face into the scene as it does on Forge Neo
- **The infotext tells the truth** - when a refine fails, the picture's generation info no longer says it was refined
- Forge Neo works as before

## v0.5.2 - Forge Neo's New Presets

- **Extras refine follows the UI preset again** - on a Forge Neo with the [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680), a refine with empty fields fell back to Euler, Simple, 20 steps, CFG 7; it now takes the selected preset's img2img values, presets of your own from the **Preset Editor** included

## v0.5.1 - Full Extras Panel and Sharp Close-ups

- **The Extras tab has the full Visage panel**: every source type, detection, mask and restore option, face models, and refine with the loaded checkpoint. Refine fields you leave empty take the settings from the picture's PNG Info
- **Sharp skin on large faces**: in **Refine**, the new **Keep the refine's skin texture** option keeps the identity from the swap and the pores, stubble and lashes from the refine, so a face that fills a close-up no longer comes out soft

## v0.5.0 - CPU by Default, GPU When You Want It

- **Visage no longer installs anything into Forge's Python environment**: it uses whatever onnxruntime Forge already has, so it cannot clash with other extensions
- **Runs on the CPU by default**: it works on every machine and leaves all the VRAM to your checkpoint
- **GPU is one click away**: set **Settings → Visage → Device** to **GPU**. Visage downloads the right onnxruntime for your card into its own folder and runs it next to Forge, without touching Forge's packages
- **Unload models** and switching back to the CPU free all the VRAM Visage used

## v0.4.0 - NVIDIA GPU and Full Beards

- **Runs on NVIDIA GPUs**: tested on an RTX 2070, about 5 times faster than on the CPU
- **Tells you when the GPU is not used**: if your Forge has the CPU-only onnxruntime and an NVIDIA card, Visage says so at startup and shows the two commands that fix it
- **Installs the right GPU build**: on a fresh install it picks the onnxruntime-gpu that matches your Forge's CUDA version (12 or 13)
- **inswapper and ReSwapper no longer fail** with a `protobuf` / `runtime_version` error on some Forge installs
- **Refine can carry a full beard over**: extend the refine area below the jaw and describe the beard in the refine prompt
- **Likeness guard**: if a restorer makes the face look less like the source than the limit you set, Visage lowers the restorer strength for that face
- **Works with DLSS 5 and other image enhancers**: Visage now swaps before extensions that enhance or upscale the finished picture, so they also improve the new face

## v0.3.0 - Integrity, PNG Info and X/Y/Z

- **Pinned SHA-256 for every model**: a download that does not match is discarded, and **Models → Verify** re-checks the files on disk
- **PNG Info / Send to** restores the Visage panel: swap model, strength, faces, boost, restorer and refine
- **X/Y/Z plot axes**: compare swap models, strength, pixel boost, restorers or refine denoise in one grid

## v0.2.0 - More Swap Models and an Optional SFW Filter

- **AlphaFace, GHOST 1/2/3, SimSwap 256/512 and HiFiFace** join HyperSwap, inswapper and ReSwapper
- **Optional SFW filter**, off by default: when you turn it on, it skips or blurs images that at least two of three NSFW models flag

## v0.1.1 - Previews and Refine Fix

- **Face indexes preview** and **Try swap** on a test image, without generating
- **Swap again after refining**: keeps the identity when the refine pass runs on turbo models
- **Identity match** in the console: how close each swapped face is to its source

## v0.1.0 - First Release

- Face swap, face restore and checkpoint refine for Forge Neo, ONNX only
