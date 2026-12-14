# Fern Desktop

A knowledge synthesis harness for Windows. Bring notes, code, datasets and research into one conversation. Follow the relationships on a timeline, open the evidence behind a claim and turn the findings into a Story with citations.

**[Download for Windows x64](https://github.com/TimothyBunker/fern-releases/releases/download/v0.2.0-beta.11/Fern-Setup-0.2.0-beta.11.exe)** · [Release notes and checksum](https://github.com/TimothyBunker/fern-releases/releases/tag/v0.2.0-beta.11) · [Watch the demo](https://coelfern.com/#demo) · [Fern-LS3](https://huggingface.co/BunkerOfficial/Fern-LS3)

## Try it with Aster Farms

Open **Explore Aster Farms** on the welcome screen. The example follows a fictional grower through three questions.

| Question | Where to look |
| --- | --- |
| Sales rose. Why did cash fall? | Trace an advance payment and an outstanding invoice on the timeline. |
| Signups doubled. Why did fewer people finish setup? | Compare mobile completion rates with release notes and support tickets. |
| Was six more hours of light worth it? | Check basil yield against energy use and a possible difference in daylight. |

The demo works without a chat account. You can also [download the example files](https://coelfern.com/#demo-files).

## Set up your own library

1. Run the signed Windows installer while connected to the internet. Confirm that the publisher is **Timothy Bunker**. Setup handles Python and PyTorch. It selects GPU acceleration on supported NVIDIA systems and supports CPU operation.
2. Select **Download models**. Fern-LS3 uses 2.89 GB, or 3.03 GB with semantic search. Allow additional space for the application, Python and PyTorch. The GPU runtime can add several gigabytes.
3. Connect a chat model to ask questions across your sources and write Stories. Fern-LS3 ranks evidence locally. Hosted chat providers receive your prompts and the context included in the conversation. Check cited passages before relying on an answer.

## Updates

For updates, close Fern and run the next installer from [Releases](https://github.com/TimothyBunker/fern-releases/releases). Automatic updates are off during the beta. Keep projects outside the program folder and back up important work before updating.

## Send feedback

[Search open and closed issues](https://github.com/TimothyBunker/fern-releases/issues?q=is%3Aissue) first. If a report matches, add anything new to it.

| I want to… | What helps |
| --- | --- |
| [Report a bug](https://github.com/TimothyBunker/fern-releases/issues/new?template=01-bug.yml) | The version, what happened and a way to reproduce it |
| [Propose a fix](https://github.com/TimothyBunker/fern-releases/issues/new?template=02-fix.yml) | A likely cause, a suggested change and how to verify it |
| [Request a feature](https://github.com/TimothyBunker/fern-releases/issues/new?template=03-feature.yml) | The task you want to do and the result you need |

An agent can [help draft a report](AGENTS.md). **Review it before sharing.** These forms are public. Use sample data and leave out personal details, logs, files, private code and credentials. [Report security concerns privately](https://github.com/TimothyBunker/fern-releases/security/advisories/new).

In Fern, open **Help → Send feedback** and choose **Save and preview**. Your draft stays on this device. **Submit via GitHub** opens a form for you to review and post. In **Help → My reports**, choose **Already posted? Link the issue** and paste the issue number or URL to check its status. If you’re using an older beta, use the links above.

## Downloads

This repository hosts Windows downloads and notices. GitHub’s automatic source archives contain the files in this repository. To install Fern, choose the **.exe** under **Assets**.

Fern Desktop builds on [Microsoft FreeHand](https://github.com/microsoft/FreeHand) and the Fern memory engine. See the [notices](NOTICES.md).
