
  A 3D browser-based view of the graph. Vue 3 + Vite + three.js + CodeMirror 6.

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/eddc50c4-e086-4ee6-81b4-c1f38abfc03d" />
<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/7c3f6d4c-1930-46ff-8269-dd7746ff21ce" />


  ## Launch

  ```sh
  graft view

  On first run it builds the SPA (viewer/dist) and opens http://127.0.0.1:9977/ in your default browser. Subsequent launches reuse the build.

  Requires http.enabled: true and endpoint_view: true in config.yaml.

  Visualization

  - Layout: deterministic Rademacher random projection of the 1024-dim embedding into 3D. Stable across reloads.
  - Node size: log-scaled by body length, clamped.
  - Node color: FNV-1a hash of primary keyword (or title if no keywords). Shared keywords → shared color, so clusters pop visually.
  - Superseded nodes: muted gray; the SUPERSEDES edge stays red so history is visible.
  - Labels: CSS2D overlays, hidden by default. Shown for nodes within ~8 units of the camera or when selected.

  Edges

  ┌────────────┬───────┬───────────────────────────┐
  │    Kind    │ Color │        Visibility         │
  ├────────────┼───────┼───────────────────────────┤
  │ Semantic   │ lime  │ top-2 outgoing per source │
  ├────────────┼───────┼───────────────────────────┤
  │ Keyword    │ sky   │ top-2 outgoing per source │
  ├────────────┼───────┼───────────────────────────┤
  │ Supersedes │ red   │ always                    │
  └────────────┴───────┴───────────────────────────┘

  Thickness is weight-bucketed into 4 quartiles.

  Search modes

  Three modes selectable from the search bar:

  - Match — calls /v1/match. STRONG navigates + dims rest; WEAK adds a banner; MISS shows no navigation.
  - Retrieve — calls /v1/search. 5-tier red→orange ramp by rank. Edges shown only where both endpoints are highlighted.
  - Explore — calls /v1/explore. Shows only the edges traversed by the beam, with the path-overlay tinted. Score box reports the bounded cosine.

  Click / inspect

  Click a node to open its panel: title, body (rendered as Markdown), keywords as chips, edges grouped by kind. Edit / save inline updates the underlying node via POST /v1/insert with supersedes: <id>.

  Build / serve / develop

  ┌────────────────────────────────────┬───────────────────────────────────────────┐
  │                Task                │                  Command                  │
  ├────────────────────────────────────┼───────────────────────────────────────────┤
  │ One-shot build                     │ cd viewer && npm install && npm run build │
  ├────────────────────────────────────┼───────────────────────────────────────────┤
  │ Dev hot reload (proxies to daemon) │ cd viewer && npm run dev (port 5173)      │
  ├────────────────────────────────────┼───────────────────────────────────────────┤
  │ Serve in production                │ the daemon serves viewer/dist at /        │
  └────────────────────────────────────┴───────────────────────────────────────────┘

  The default graft view always picks up the latest viewer/dist — rebuild after pulling changes.

  Configuration

  http:
    enabled: true
    endpoint_view: true
    viewer_path: viewer/dist
    view_anonymize: false       # set true to strip titles
    view_keyword_scope: ""      # set to a keyword to RBAC-lite

  view_anonymize is for screenshots / demos: titles become opaque hashes, bodies vanish, the topology stays visible.

  view_keyword_scope is for multi-team setups: only nodes that carry that keyword are sent to the viewer (server-side filter). Combine with readonly_token for a per-team dashboard.