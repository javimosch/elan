# elan

Animation clips from poses, built for coding agents: your agent writes poses, `elan` generates the motion on a
CPU, checks it in numbers and exports a GLB, or puts it on your own rigged character.

**Free for noncommercial use. Commercial use needs a licence: javi@intrane.fr** ([Machin Technologies](https://machin-technologies.intrane.fr))

**Status:** experimental. Motion is visibly short of motion capture. GLBs were checked in Godot 4.7 only.

## Install (Linux x86_64 with AVX2, glibc 2.35 or newer, e.g. Ubuntu 22.04)

Needs `libgomp1`, `ffmpeg`, and `git` with `git-lfs` for the model.

    N=elan-0.2.0-linux-x86_64; B=https://github.com/javimosch/elan/releases/download/v0.2.0
    curl -fsSLO $B/$N.tar.gz -O $B/$N.tar.gz.sha256
    sha256sum -c $N.tar.gz.sha256 && tar xzf $N.tar.gz && cd $N

The motion model is NVIDIA's and is not included (about 723 MB, about 1.1 GB of RAM when running). Get it
inside the `elan` folder:

    GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/NVlabs/motionbricks vendor/motionbricks
    git -C vendor/motionbricks lfs pull --include=motionbricks/assets/onnx/soma/mmm_v6_soma_fp32.onnx

## Use

    bin/elan guide                                      # everything an agent needs
    bin/elan make squat stand kick stand -o kick        # kick.glb, kick.png, kick.clip
    bin/elan retarget kick hero.glb -o hero_kick        # on your own rigged character
    bin/elan contacts kick && bin/elan plant kick       # hold sliding feet

Judging and reusing motion (no model needed for these):

    bin/elan review kick                                # sheets, graphs and findings; exit 70 means it fails
    bin/elan blend stand wave_in stand -o hello         # pose to pose, deterministic
    bin/elan kimodo-ingest clip.npz -o take             # bring in a Kimodo (SOMA77) clip; you generate it, under NVIDIA's terms
    bin/elan export-bvh take                            # hand it to another tool

`bin/elan help-json` lists every command (BVH mocap ingest, motion matching, arm styling, motion metadata and more).

`bin/` can be linked onto your `PATH`. `tools/video_marks.py` (video to marks) needs MediaPipe, which you
install yourself: `ELAN_MP_PYLIB`, `ELAN_MP_MODEL`.

## Update

`elan update --check` asks GitHub for the latest release and exits 5 with its download address if it is newer than this one. elan is a tarball (the binary, ONNX Runtime, poses), so it does not replace itself: download the new tarball, check its `.sha256`, and unpack it over the old folder. `ELAN_SERVER` points the check at another URL.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE): personal, hobby, study and other noncommercial use is free.
This is not open source, and the source is not published.

**Commercial use needs a licence.** That includes using elan on a commercial project, and making animations for
one with it. To buy, pay 99 EUR once for a business of up to 10 people, covering all the Machin Technologies commercial tools: [price and licence terms](https://machin-technologies.intrane.fr/#terms). Larger companies: **javi@intrane.fr**.

**Disclaimer.** The licence, free or bought, covers elan only. Its dependencies and the models it runs have
their own licences, which you must comply with and which may require a separate licence for your use. See
[NOTICE](NOTICE). The software comes as is, without warranty.
