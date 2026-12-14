# Fern Desktop

A knowledge synthesis harness for Windows. Bring notes, code, datasets and research into one conversation. Follow the relationships on a timeline, open the evidence behind a claim and turn the findings into a Story with citations.

**[Download for Windows x64](https://github.com/TimothyBunker/fern-releases/releases/download/v0.2.0-beta.10/Fern-Setup-0.2.0-beta.10.exe)** · [Release notes and checksum](https://github.com/TimothyBunker/fern-releases/releases/tag/v0.2.0-beta.10) · [Watch the demo](https://coelfern.com/#demo) · [Fern-LS3](https://huggingface.co/BunkerOfficial/Fern-LS3)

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

## Updates and feedback

For updates, close Fern and run the next installer from [Releases](https://github.com/TimothyBunker/fern-releases/releases). Automatic updates are off during the beta. Keep projects outside the program folder and back up important work before updating.

[Report a problem](https://github.com/TimothyBunker/fern-releases/issues/new) with the app version, Windows version and steps to reproduce it. Issues are public. Leave out private files, conversations, credentials and logs containing personal information.

This repository hosts Windows downloads and notices. GitHub’s automatic source archives contain the files in this repository. To install Fern, choose the **.exe** under **Assets**.

Fern Desktop builds on [Microsoft FreeHand](https://github.com/microsoft/FreeHand) and the Fern memory engine. See the [notices](NOTICES.md).
