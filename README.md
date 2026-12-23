# Video Export Check

**One export. Four platforms. Know what needs attention before you publish.**

A lightweight, privacy-conscious video preflight tool by **[Pawtel Studio](https://github.com/pawtelstudio)**. Check a local MP4 or MOV against selected Instagram Reels, YouTube Shorts, TikTok and LinkedIn requirements, compare them with your own delivery brief, and save a shareable technical report.

**[Try the live demo](https://pawtelstudio.github.io/video-export-check/)** · [Download the portable HTML](https://github.com/pawtelstudio/video-export-check/raw/refs/heads/main/index.html) · [Privacy](PRIVACY.md)

![A synthetic MP4 passes three of five upload options, fails one and leaves one unverified.](preview.png)

## Try it in under a minute

1. Open the live demo and choose **A/B demo**, then **Compare A and B**. Both clips are synthetic; no file of your own is needed.
2. Choose **Check my video** to analyse a local MP4 or MOV. The five rows cover four platforms (LinkedIn has distinct desktop and mobile checks). Enter a TikTok upload limit if you know the one shown in your account.
3. Review the measured values and suggested corrections. Add a custom brief or optional delivery targets if needed.
4. Save the report as HTML, or print it to PDF with browser headers and footers disabled.

## What it checks

- Displayed dimensions, aspect ratio, duration, average frame rate, audio presence, file size and estimated video bitrate, where supported.
- Selected platform rules separately from your custom delivery targets.
- A/B examples, metadata review signals and missing or conflicting measurements.

**PASS** means the selected checks matched. **FAIL** identifies a measured mismatch. **REVIEW** calls for judgement. **Not verified** means the evidence is missing or conflicting. None of these statuses guarantees upload acceptance, smooth playback, sound quality, rights clearance or complete privacy.

## Local by design

The file is processed in your browser. The app does not upload media, require an account, call an AI model or send analytics. The portable HTML includes its own browser reader, examples and font; save it locally and open it in desktop Chrome, even offline. The hosted page itself is served by GitHub Pages; [see the privacy note](PRIVACY.md).

## Release and validation

Public showcase **v0.3.2**. The private development build passed 21 Python and 44 JavaScript automated tests, plus a 68,103-combination frame-rate sweep. Desktop Chrome UI, offline workflows and reports were tested across 16 viewport widths. The sample shown above uses synthetic media. The published showcase retains the same reader and scoring logic.

Supported preview: modern desktop Chrome. Safari, Firefox, Edge, physical mobile devices and live platform uploads have not been independently confirmed. The selected rules were reviewed on 21 December 2026; they are fixed in the app rather than updated automatically. [Sources and scope](PLATFORM-CHECKS.md).

## Project authorship

**Challenge.** A video may meet the selected requirements of one platform and fail another. Creators need a clear technical review before delivery, including checks against their own brief.

**Studio role.** Pawtel Studio - project concept, requirements, product direction, visual identity and release decisions.

**AI contribution.** OpenAI Codex - software implementation, UI, automated checks and documentation. The live checker uses deterministic local code, not an AI service.

**Result and validation.** A working public showcase with local MP4/MOV checks, synthetic A/B examples and downloadable reports. See [release and validation](#release-and-validation) for tested environments and outstanding checks.

This is a limited public showcase, not a distribution of the internal development archive or a client deployment. [Use and credits](USE-AND-CREDITS.md). [Explore Pawtel Studio](https://github.com/pawtelstudio).
