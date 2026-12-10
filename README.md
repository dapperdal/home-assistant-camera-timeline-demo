# Camera timeline demo

## The finished Home Assistant timeline

I dropped the yearly Ring archive subscription and used a Raspberry Pi and hard drive to keep recordings at home. The Home Assistant timeline opens on Today and lets me switch cameras or jump to an earlier date. Ring still handles camera events and streaming.

![The finished timeline on a phone, beside the inactive Ring plan. Footage is hidden and the times are examples.](docs/images/finished-timeline.png)

![Recordings are stored on a Raspberry Pi and hard drive, then browsed in Home Assistant.](docs/images/local-recording-setup.png)

[Read the project write-up](https://iamdarren.com/projects/self-hosted-camera-recordings/) · [Try the public demo](https://iamdarren.com/projects/self-hosted-camera-recordings/demo/)

## Run the standalone demo locally

Open index.html in any modern browser. Today, yesterday and three days ago have fictional events. Select a camera or pick another date to see the empty state. There is no backend, cloud access, account, camera integration, loading of personal data or clip playback. This is a standalone illustration of the interface, not a copy of the production Home Assistant configuration.

For a future integration, keep camera access and recording playback behind your own authenticated Home Assistant setup. Do not publish real URLs, entities, IDs, tokens, configs, clips, unredacted screenshots, logs or deployment history. Review licensing and dependencies before publishing any extracted integration code.
