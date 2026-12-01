
# Introduction

The Fraunhofer `demo-mpegh` module is an extension of the `demo-main` module in [AndroidX Media3](https://github.com/androidx/media) ExoPlayer. It uses the set/get codec parameter extension API, introduced in AndroidX Media r1.10.0, to:

* retrieve the MPEG-H AudioSceneConfig XML from the decoder
* send MPEG-H ActionEvent XML to control the audio scene (preset selection, object positioning, accessibility settings, preferred language, ...)
* embed the [MPEG-H Browser UI][] in a WebView for interactive MPEG-H control

![demo_mpegh_overview](img_demo_mpegh_overview.png)

For an overview of the complete MPEG-H Audio receiver ecosystem, see the [MPEG-H Audio Wiki](https://github.com/Fraunhofer-IIS/mpeg-h-audio/wiki).

# Prerequisites

This demo project requires AndroidX Media / ExoPlayer **1.11.1 or later** with the [MPEG-H decoder extension][] built and installed.

# Build instructions

See the [build instructions](Build-instructions).

# Integration & Adaptation Guide

This guide explains how the `demo-mpegh` module extends the standard ExoPlayer demo, and outlines the steps required to integrate the MPEG-H features into your own player implementation:

* [Implementing the MPEG-H system settings](MpeghSystemSettings)
* [MPEG-H Codec Parameter & Persistency Handling in PlayerActivity](MpeghCodecParameters)
* [MPEG-H User Interface integration](MpeghBrowserUI)
* [PlayerActivity integration](PlayerActivityIntegration)

# Contributing

To contribute, submit a pull request to the upstream repository:

1. Create a fork from the latest master branch.
2. Apply changes to your fork.
3. Add your author details to [AUTHORS.md](authors).
4. Create a pull request containing a detailed description of the changes.

# Links

* [MPEG-H official site](https://mpegh.com)
* [Fraunhofer IIS MPEG-H Audio](https://www.iis.fraunhofer.de/en/ff/amm/broadcast-streaming/mpegh.html)
* [Fraunhofer IIS MPEG-H Decoder](https://github.com/Fraunhofer-IIS/mpeghdec)
* [Fraunhofer IIS MPEG-H Browser UI](https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui/wiki)

# License

See the [LICENSE.txt](license) file for the terms of use that apply to the software in this repository.

Fraunhofer supports MPEG-H product development by offering software, documentation, and technical support. Fraunhofer also operates the MPEG-H Trademark Program to verify interoperability of end products. Visit the [MPEG-H site](https://mpegh.com) for details.

For inquiries, contact amm-info@iis.fraunhofer.de.



[MPEG-H Browser UI]: https://github.com/Fraunhofer-IIS/mpeg-h-browser-ui
[MPEG-H decoder extension]: https://github.com/androidx/media/tree/release/libraries/decoder_mpegh
