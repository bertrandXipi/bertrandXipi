### Bertrand Vernot · e-commerce developer since 2015, now building with AI agents

I run **Xipirons**, a web studio in the French Basque Country. For ten years I have built and maintained online
shops (PrestaShop, Shopify) and websites for food brands, chocolatiers, fashion labels, hotels and restaurants:
migrations, checkout, speed, catalogues, product photography, the night-before-launch stuff.

**How I work with AI.** AI alone makes average, generic work. I use it as hands, not as a brain: I set the idea,
the constraints and the taste, let agents explore wide and fast, then choose, cut and verify. Every day I supervise
several coding agents in parallel, some of them running overnight, on real client shops. What keeps that safe is
method: production gates, tested rollbacks, deterministic scripts for everything a model should not decide.

Now accelerating on **Grok**: the xAI API already drives my agent cockpit, and I plan to start sharing builds
publicly as I scale up.

#### E-commerce × AI
| Project | |
|---|---|
| [**ecommerce-agent-playbook**](https://github.com/bertrandXipi/ecommerce-agent-playbook) | 13 battle-tested agent skills for PrestaShop and Shopify: safe live deploys, replayable 1.7 → 9 migrations, go-live nights with automatic rollback, read-only audits, speed, comparable mockups, art directions, catalogue-scale photo direction. |
| [**shopify-agent-team**](https://github.com/bertrandXipi/shopify-agent-team) | Embedded Shopify app: 16 AI agents for a food e-shop, inside the admin. Agents read and propose; every write is a before/after card a human validates. |
| [**kilometro**](https://github.com/bertrandXipi/kilometro) · [live](https://kilometro.xipirons.fr/) | A real product: Strava export or GPX → 50×70 wall poster. In-browser parsing, tested home-location masking, Stripe checkout, print-ready export. |
| [**food-shop-audit-engine**](https://github.com/bertrandXipi/food-shop-audit-engine) | Deterministic pre-audit of food e-shops from public data only: every finding sourced, dated and recomputable. |
| [**geo-audit-food-brands**](https://github.com/bertrandXipi/geo-audit-food-brands) · [live](https://bertrandxipi.github.io/geo-audit-food-brands/) | Is a food brand cited by AI assistants? Reproducible panels, every figure tied to a hashed raw answer. |
| [**affiliate-media-geo**](https://github.com/bertrandXipi/affiliate-media-geo) · [live](https://bertrandxipi.github.io/affiliate-media-geo/) | Data-driven affiliate comparator for SEO and GEO: real-vs-fake price drop detector, public A–E score, room planner. |
| [**before-after-demo**](https://github.com/bertrandXipi/before-after-demo) · [live](https://bertrandxipi.github.io/before-after-demo/) | Redesign proposals on the live page, retouched in a headless browser: nothing is written on the client's site. |

#### AI video for small shops
| Project | |
|---|---|
| [**what-if-shorts**](https://github.com/bertrandXipi/what-if-shorts) · [live](https://bertrandxipi.github.io/what-if-shorts/) | A vertical cartoon series made in code: one character rig, one JSON per episode, sourced facts, automatic QC. |
| [**remotion-product-video**](https://github.com/bertrandXipi/remotion-product-video) · [live](https://bertrandxipi.github.io/remotion-product-video/) | 15 s vertical product videos from a Shopify catalogue: one JSON per product, batch render of a whole shop. |
| [**blender-claude-3d-shorts**](https://github.com/bertrandXipi/blender-claude-3d-shorts) · [live](https://bertrandxipi.github.io/blender-claude-3d-shorts/) | 3D product films directed by Claude Code in Blender over MCP. |
| [**ai-timelapse-pilot**](https://github.com/bertrandXipi/ai-timelapse-pilot) · [live](https://bertrandxipi.github.io/ai-timelapse-pilot/) | One-night pilot of AI before/after timelapses, with an honest report: 5/10, not client-ready yet. |

#### Agents and tooling
| Project | |
|---|---|
| [**cockpit-mcp**](https://github.com/bertrandXipi/cockpit-mcp) | MCP bridge + **Grok copilot** to supervise parallel coding agents. The AI reads and nudges; it can never approve an irreversible action. Stdlib only, 41 tests, CI. |
| [**work-trace**](https://github.com/bertrandXipi/work-trace) | Firefox extension + Native Messaging host: "keep and close" turns an AI thread into a structured note committed to Git. Secret detection, nothing ever fires on tab close. |
| [**cockpit-graphe**](https://github.com/bertrandXipi/cockpit-graphe) | Supervises a dozen coding sessions by what they deliver: schema-validated reports, task graph with a done-definition engine, WIP limit. |
| [**second-brain-watch**](https://github.com/bertrandXipi/second-brain-watch) · [live](https://bertrandxipi.github.io/second-brain-watch/) | Post a link in Discord, get a structured note in Obsidian; self-healing cloud VM. |
| [**paper-trading-agents**](https://github.com/bertrandXipi/paper-trading-agents) | LLM agents debate trades, only a deterministic script accepts them. Paper money, walk-forward validation, real-money lock. |

#### Creative, data and maps: human ideas, AI hands
| Project | |
|---|---|
| [**The AOP Cheese Metro**](https://github.com/bertrandXipi/aop-cheese-metro) · [live](https://bertrandxipi.github.io/aop-cheese-metro/) | France's 47 protected cheeses as a metro map. 10 identity routes explored by AI, one chosen by me, and why. |
| [**Last glaciers of the Pyrenees**](https://github.com/bertrandXipi/glaciers-pyrenees-3d) · [live](https://bertrandxipi.github.io/glaciers-pyrenees-3d/) | 1850 → 2050 in 3D, every number sourced. |
| [**Pouls**](https://github.com/bertrandXipi/pouls-transports) · [live](https://bertrandxipi.github.io/pouls-transports/) | Every bus, tram and train of the Basque Country as a pulse of light. Homemade WebGL2, 13 open GTFS feeds. |
| [**Bayonne in 7 layers**](https://github.com/bertrandXipi/bayonne-7-couches) · [live](https://bertrandxipi.github.io/bayonne-7-couches/) | Read a city like an urban planner, for any French town. |
| [**Mushrooms of Aspe**](https://github.com/bertrandXipi/champignons-aspe) · [live](https://bertrandxipi.github.io/champignons-aspe/) | Where to look today across the Somport pass. Rust tools with zero crates. |
| [**Octane Comp, ACES**](https://github.com/bertrandXipi/octane-aces-comp) · [live](https://bertrandxipi.github.io/octane-aces-comp/) | Real-time GPU compositing, strict ACES / OpenColorIO pipeline. |
| [**Xipirons Immo**](https://github.com/bertrandXipi/xipirons-immo) | 3D studios for land plots, built on French cadastral data. |
| [**isometric-pyrenees**](https://github.com/bertrandXipi/isometric-pyrenees) · [live](https://bertrandxipi.github.io/isometric-pyrenees/) | SimCity-2000-style isometric map from open IGN data, rendered in three.js. |
| [**scot-pays-basque-map**](https://github.com/bertrandXipi/scot-pays-basque-map) · [live](https://bertrandxipi.github.io/scot-pays-basque-map/) | Open-data map of 166 municipalities for elected officials: indicators, 366 indexed deliberations. |
| [**aop-cheese-areas-map**](https://github.com/bertrandXipi/aop-cheese-areas-map) · [live](https://bertrandxipi.github.io/aop-cheese-areas-map/) | The 47 AOP cheese areas of France from official INAO data: reproducible pipeline, GeoJSON, MapLibre map without API key. |

#### Stack
PHP / PrestaShop · Shopify / Liquid · Python · JavaScript / TypeScript · Rust · WebGL, Three.js, MapLibre, deck.gl ·
Remotion, Blender · MCP · Claude Code, Grok, Gemini

[xipirons.fr](https://xipirons.fr/en) · portfolio and client work
