<a href="https://armsb.sheshlabs.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./moonlight-dark.webp">
    <img width="100%" src="./moonlight-light.webp" alt="Ananya Raj Mohan Singh Bhadauriya (ARMSB) · Unnao, India · Personal portfolio">
  </picture>
</a>

I’m Ananya, a student, developer and writer. I founded [Shesh Labs](https://www.sheshlabs.com/) to explore [new AI architectures](https://www.sheshlabs.com/research#roadmap) that could solve harder problems on hardware more people can afford.

## [1.01x](https://github.com/SheshLabs/1.01x)

<a href="https://armsb.sheshlabs.com/work/1-01x/"><img align="right" width="19%" src="./1-01x.svg" alt="Explore 1.01x on my portfolio"></a>

If I add a failing test without changing the package it tests, should a coding agent run the type checker again? I built a [Python controller](https://github.com/SheshLabs/1.01x/blob/main/repairs/reuse.py) that tracks which files each check depends on and reuses the result when those inputs stay the same.

At Shesh Labs, we ran [336 repair trials on 16 Python bugs](https://www.sheshlabs.com/repository-checks). A local Qwen2.5-Coder-1.5B model chose from three patches. I compared 1.01x with rerunning every check. Both got **40 of 48 fixes right** in each workflow.

| Starting point | Type checks (rerun → reuse) | CPU time per correct fix |
| --- | ---: | ---: |
| Add a failing test | 171 → 123 | **9.09% less** |
| Test already present | 123 → 123 | **0.85% more** |

I missed my 10% savings target. Another shortcut taught me why I count correct fixes. Reusing results by command name alone made all 48 attempts look successful. Only 21 passed independent checks.

**[Public repository](https://github.com/SheshLabs/1.01x)** · [Benchmark data](https://github.com/SheshLabs/1.01x/tree/main/benchmarks) · [Verify offline](https://github.com/SheshLabs/1.01x#verify-the-results) · [Compare workflows](https://armsb.sheshlabs.com/work/1-01x/#benchmark) · [Replay a repair](https://www.sheshlabs.com/repository-checks#trace)

## Selected work

<a href="https://box.sheshlabs.com/"><img align="left" width="88" src="https://raw.githubusercontent.com/SheshLabs/SheshBox/main/public/favicon.svg" alt="Open SheshBox"></a>

**[SheshBox](https://box.sheshlabs.com/)**<br>
I built [250 browser tools](https://github.com/SheshLabs/SheshBox/blob/main/docs/tools.md) for files I’d rather keep on my device. I can reorder a PDF or resize, watermark and convert a batch of photos without uploading them. [Source and offline checks](https://github.com/SheshLabs/SheshBox)

<br clear="left">

<a href="https://armsb.sheshlabs.com/work/unnao-360/"><img align="left" width="88" src="./unnao-360.png" alt="Unnao 360"></a>

**[Unnao 360](https://armsb.sheshlabs.com/work/unnao-360/)**<br>
A print shop in my hometown told me how easily orders get mixed up in a rush. I built [PrintDrop](https://unnao360.sheshlabs.com/print) so you can send a file ahead and collect your pages with a four-digit PIN.

<br clear="left">

<a href="https://armsb.sheshlabs.com/unambig/"><img align="left" width="88" src="https://raw.githubusercontent.com/armsbh/unambig/main/web/mark.svg" alt="Open unambig"></a>

**[unambig](https://armsb.sheshlabs.com/work/unambig/)**<br>
A Friday evening call in Los Angeles can land on Saturday morning in Unnao. I built unambig to catch mix-ups like that in messages, calendar invites and spreadsheets. [Live demo](https://armsb.sheshlabs.com/unambig/) · [GitHub repo](https://github.com/armsbh/unambig)

<br clear="left">

<a href="https://github.com/armsbh/EnterpriseRouter"><img align="left" width="88" src="./enterprise-router.png" alt="Enterprise Cloud Router"></a>

**[Enterprise Cloud Router](https://github.com/armsbh/EnterpriseRouter)**<br>
I wrote [three agents in Python](https://github.com/armsbh/EnterpriseRouter/blob/main/app.py#L38-L65) to turn a client brief into a cloud architecture proposal. The Streamlit prototype lets you trace each agent’s assumptions.

<br clear="left">

<a href="https://armsb.sheshlabs.com/writing/"><img align="left" width="88" src="./compute-papers.png" alt="The Compute Papers, issues 1 and 2"></a>

**[The Compute Papers](https://armsb.sheshlabs.com/writing/)**<br>
Who controls India’s access to AI? I write about the models in [Swims or Subscribes](https://armsb.sheshlabs.com/writing/swims-or-subscribes/) and the chips in [Tracked Silicon, Borrowed Blueprints](https://armsb.sheshlabs.com/writing/tracked-silicon-borrowed-blueprints/).

<br clear="left">

---

[Portfolio](https://armsb.sheshlabs.com/) · [LinkedIn](https://www.linkedin.com/in/armsb/) · [ananya@sheshlabs.com](mailto:ananya@sheshlabs.com)
