# MotionForge — Text to Video Studio

A static, browser-based text-to-video studio. It uses the official `@huggingface/inference` JavaScript client and Hugging Face Inference Providers to request a real clip from **Wan 2.2 TI2V 5B** through the `fal-ai` provider.

## Run it

No build step or Node.js installation is required. Open `index.html` in a modern browser, or publish this folder on any static host (GitHub Pages works).

1. Open the site.
2. Connect an eligible Hugging Face access token that has **Inference Providers** permission.
3. Enter a descriptive prompt and choose a visual direction.
4. Select **Generate video**. The app waits for the provider's real result and displays the returned video.
5. Download the MP4 or keep it in the browser's local library.

## Model and provider

- Model: `Wan-AI/Wan2.2-TI2V-5B`
- Provider: `fal-ai`
- Task: text-to-video
- Model card: https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B?inference_provider=fal-ai
- Hugging Face task docs: https://huggingface.co/docs/inference-providers/en/tasks/text-to-video

Provider access, model availability, rate limits, credits and pricing are controlled by Hugging Face and the selected provider. Check the provider account before generating; usage may consume credits or incur charges.

## Token security

This app is intentionally static and has no server. A visitor connects their own token in the browser. The token is held in JavaScript memory for the current tab only; it is not stored in localStorage, IndexedDB, source files, or GitHub. It is sent to Hugging Face when making a generation request. Do not paste a token into a public chat or commit it to a repository.

A static GitHub Pages app cannot safely hold one shared API secret for all visitors. For a shared public service, replace the BYO-token flow with an authenticated server-side proxy, usage controls and abuse protection. Do not expose a provider key in frontend code.

## Local library

Generated video blobs and prompts are stored locally in the browser's IndexedDB. They are not uploaded to this repository or a public gallery. Clearing browser site data may remove those saved clips, so download any video you want to keep.

## Limitations

- The first version uses the Wan 2.2 TI2V 5B model through the `fal-ai` provider.
- It uses the provider's supported defaults for video shape, duration and encoding; the page does not pretend to control settings that are not part of the documented text-to-video input schema.
- Generation happens on the remote provider, not on the visitor's computer. A supported token and provider availability are required.
- The Hugging Face JavaScript client is loaded from jsDelivr at runtime, so the browser needs internet access.

## License

MIT. See `LICENSE`.
