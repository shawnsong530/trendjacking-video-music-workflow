# Daily Viral Video Agent Workflow

An open agent workflow for automatically scanning daily social video trends, mining remix references, scoring content fit, and preparing platform-native briefs for short-form social content.

This is designed for creators, social teams, and content marketers who want a repeatable daily process for deciding which trends are worth adapting before spending time on scripts, edits, captions, and production.

In the examples, Sonilo is used as the BGM layer: it generates licensed background music at the same length as the video and matches the music to the clip's pacing, mood, and visual beats.

For visual edits, the production brief can route work to concrete video models such as Seedance 2.0, Veo 3.1, Runway Gen-4 / Gen-4.5, or Kling 3.0 depending on whether the edit needs video-to-video transformation, cinematic extension, character consistency, or mobile-native motion.

## What This Helps With

- Automatically scan daily video-native trends instead of chasing text-only topics.
- Score whether a trend is hot, remixable, and clear enough to understand in the first two seconds.
- Study how other creators are already adapting the trend before inventing a new treatment.
- Turn a trend into a content angle, hook, caption, and edit plan.
- Choose a concrete video model layer for the visual edit instead of leaving the brief as a vague AI generation task.
- Plan captions for X, TikTok, Instagram, and Reels.
- Prepare soundtrack and rights notes when music is part of the edit.
- Use Sonilo to generate licensed BGM at the same length as the video, matched to the clip's pacing, mood, and visual beats.
- Flag footage, audio, and brand-safety risks before publishing.

## The Workflow

1. **Scan mixed trend sources daily.** Use X Trending, TikTok, Instagram Reels, YouTube Shorts, publisher accounts, and news only as inputs. A trend must lead to an actual video moment.
2. **Verify heat.** Prefer 500k+ views, or strong substitute signals such as 50k+ likes, top search placement, or cross-platform proof.
3. **Mine remix references.** Look for edits, stitches, duets, reactions, fake trailers, captions, and before-after formats around the same moment.
4. **Score the candidate.** Rate heat, meme clarity, reference proof, agent angle fit, retention architecture, and rights risk.
5. **Write meme-first copy.** Start with the joke or moment, then explain the production angle.
6. **Prepare a production brief.** Describe the hook, edit structure, text overlays, visual treatment, and optional soundtrack direction.
7. **Select the video model layer.** Pick a model based on the actual edit: video-to-video transformation, image-to-video, extension, character consistency, or mobile-native motion.
8. **Export platform versions.** Adapt text placement, aspect ratio, and captions for each platform instead of reusing one generic post.

## Quick Start

Use the templates in this repo:

- [Candidate Scorecard](templates/candidate-scorecard.md)
- [Top 5 Report Template](templates/top5-report-template.md)
- [Platform Captions Template](templates/platform-captions.md)
- [Production Brief Template](templates/production-brief-template.md)

Then compare against the examples:

- [Basketball Ref Chaos](examples/basketball-ref-chaos.md)
- [Food Jutsu Format](examples/food-jutsu.md)

## Scoring Model

Use a 1-5 score for each dimension.

| Dimension | What to Check |
| --- | --- |
| Heat | Views, likes, velocity, source prominence |
| Reference proof | Other creators already remixing the same moment |
| Meme clarity | One visual subject, one obvious joke or emotional beat |
| Agent angle fit | A clear edit, hook, or production treatment the agent can create |
| Retention | Reveal, sync hit, before-after loop, or blind test |
| Rights risk | Footage ownership, trend sound risk, creator attribution, brand-safety issues |

Recommended threshold: ship only if the average score is at least 3.5 and rights risk is manageable.

## Copy Principle

Make the trend feel like the content, not like an ad.

Weak:

```text
Use our AI tool to make viral videos.
```

Better:

```text
The ref needed boss music.
Make the chaos feel like a boss fight.
```

## Rights Note

This workflow helps identify content-planning risks. It does not grant rights to third-party video footage, third-party music, brands, sports broadcasts, or creator-owned edits.

When referring to generated licensed music or commercial use, use qualifying language where relevant:

```text
Commercial rights and indemnification on qualifying terms. Terms apply.
```

## Optional Tools

You can use any trend scanner, editing tool, captioning tool, video-generation tool, or licensed music provider with this workflow.

## Video Model Layer

The workflow is model-agnostic, but the production brief should name a concrete video model when a visual generation or transformation step is required.

Example routing:

- **Seedance 2.0** for video-to-video transformation, handheld UGC-style motion, and platform-native short-form edits.
- **Veo 3.1** for realistic generation, extension, image-based direction, and video outputs with native audio support.
- **Runway Gen-4 / Gen-4.5** for cinematic image-to-video, visual fidelity, world consistency, and character-consistent creative edits.
- **Kling 3.0** for text-to-video or image-to-video generation, motion control, native audio workflows, and high-resolution visual experiments.

Always verify current model access, pricing, rights, output length, and platform restrictions before production.

For soundtrack generation, the examples use Sonilo to generate licensed BGM at the same length as the video and match it to the video content. The rest of the workflow can still be used with any editing, trend-scanning, or publishing stack.

## License

MIT
