---
title: "Audio and video embeds"
date: 2026-12-09
description: "How to put audio and video in a post."
tags: ["music", "howto"]
draft: false
---

This is a Hello world on embedding stuff. So chill.

## SoundCloud

Paste the site's embed `<iframe>` code straight into the Markdown.
<iframe width="100%" height="300" scrolling="no" frameborder="no" allow="autoplay; encrypted-media" src="https://w.soundcloud.com/player/?url=https%3A//api.soundcloud.com/tracks/soundcloud%253Atracks%253A2442788508&color=%238c7c74&auto_play=false&hide_related=false&show_comments=true&show_user=true&show_reposts=false&show_teaser=true&visual=true"></iframe><div style="font-size: 10px; color: #cccccc;line-break: anywhere;word-break: normal;overflow: hidden;white-space: nowrap;text-overflow: ellipsis; font-family: Interstate,Lucida Grande,Lucida Sans Unicode,Lucida Sans,Garuda,Verdana,Tahoma,sans-serif;font-weight: 100;"><a href="https://soundcloud.com/pbnj9" title="pbnj" target="_blank" style="color: #cccccc; text-decoration: none;">pbnj</a> · <a href="https://soundcloud.com/pbnj9/clowns" title="Clowns" target="_blank" style="color: #cccccc; text-decoration: none;">Clowns</a></div>

## Spotify
<iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/track/6GAyEu8Qns79R2MUKiAkZB?utm_source=generator&si=2bf23ca9ea92448d" width="100%" height="152" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>

## YouTube

{{< youtube TB4es2Rqik8 >}}

## Audio file

Put the file in `static/audio/` and reference it by path:

<audio controls src="/audio/drum-sample-full.wav"></audio>

<!-- ## Video file

Put the file in `static/video/`:

<video controls width="100%" src="/video/example.mp4"></video> -->
