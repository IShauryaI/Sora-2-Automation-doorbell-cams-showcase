# Sora 2 video automation

An n8n workflow that turns a short idea into a video and posts it to YouTube, Instagram and TikTok without manual steps. The videos look like doorbell camera clips of normal moments that turn silly.

This page describes the workflow. The workflow file itself is private.

<img width="1663" alt="The workflow in n8n" src="https://github.com/user-attachments/assets/6b86ed0e-623c-471d-9560-b21f72e58df9" />

## How it works

1. **Idea:** the workflow starts with a short idea.
2. **Prompt:** Claude writes a full video prompt with the scene, the camera and the sound.
3. **Video:** the prompt goes to Sora 2 through the Kie API. The workflow waits until the video is ready.
4. **Post:** the video is uploaded to Blotato, which posts it to each platform one after another.

## Tools

n8n, Claude, Sora 2, Kie and Blotato

## Good to know

- The videos are made by AI. Each platform asks creators to label videos like these.
- Every video costs money through the Kie API.
