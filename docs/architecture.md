# Architecture

How the app is put together: the flow from story to ride, the folders and where to add a provider. This moved here
from the README.

A single Next.js app, with TypeScript, Tailwind CSS, zod and hand-drawn SVG.

```text
Story text --> POST /api/extract --> Provider adapter --> Validated events
                                                                |
                 Manual entry --> event editing ----------------+
                                                                v
                                     buildTrack --> Ride stage --> PNG export
                                                        ^
                                                        |
                                              Optional event editing
```

The AI layer and the rendering engine are independent. The AI produces structured events, and the track generator reads only those events, so changing the provider never touches the visuals, and manual events work with no AI at all. Lint rules enforce this boundary.

| Path | Contents |
| --- | --- |
| `src/app/` | Routes, the root layout and the extraction endpoint |
| `src/components/` | UI for the story, review and ride stages |
| `src/lib/ai/` | Provider-agnostic extraction and the Claude adapter |
| `src/lib/events/` | The shared event schema and pure editing logic |
| `src/lib/story/` | Pure rules for the story input |
| `src/lib/track/` | The pure roller-coaster track generator |
| `src/lib/export/` | Pure preparation of the ride image |
| `src/lib/ride/` | Pure timing and geometry for Ride it playback |
| `src/lib/lenses/` | Pure ride lenses: parts of life, decades and ages |
| `src/lib/share/` | Pure share-link encoding and social share URLs |
| `src/lib/together/` | Pure Ride together: lining two to four rides up in time, and the group link |
| `src/lib/saved/` | Pure shape of the rides saved on the device (one ride, and the shelf of up to 12) |
| `e2e/` | Browser tests for the full user journey |
| `docs/` | The product blueprint and these guides |

To add a provider, implement the `EventExtractor` interface in `src/lib/ai/extractor.ts`.
