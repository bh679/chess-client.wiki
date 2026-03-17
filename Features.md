[[Home]] · Features

# Features

Comprehensive documentation of all implemented features in the Chess client application.

## Core Gameplay
- [[Feature: Chess Board]] — interactive board with drag-and-drop, click-to-move, and touch support
- [[Feature: Game Rules Engine]] — move validation, check/checkmate/stalemate detection, draw conditions
- [[Feature: Piece Promotion]] — modal dialog for pawn promotion choices
- [[Feature: Premoves]] — queue a move during opponent's turn, auto-executes when your turn begins
- [[Feature: Live Move Review]] — persistent move bar to review past moves during live games without abandoning

## Game Modes
- [[Feature: Standard Chess]] — classic chess with standard starting position
- [[Feature: Chess960]] — Fischer Random Chess with randomized back rank
- [[Feature: Live Multiplayer]] — real-time online play via WebSocket with room codes, quick match, and server-authoritative game state
- [[Feature: Green Copy Link Button]] — waiting room copy link button styled green for visual prominence
- [[Feature: Pre-Game Settings Lobby]] — lobby phase for Friends mode where both players negotiate time control, Chess960, and colors before starting; video connects at lobby entry
- [[Feature: Lobby Redesign]] — inline lobby panel below the board (replaces modal); room code in header; pieces faded to 30% opacity; camera feed on board squares during pre-game; dynamic ready labels
- [[Feature: Lobby Flash on Board Touch]] — lobby panel pulses with a glowing border ring when the board is tapped during the pre-game lobby, directing attention to the Ready button
- [[Feature: Lobby Board Sync]] — board orientation, chess960 position, and timer display all reflect lobby settings in real time (color swap flips board, TC change shows clock, chess960 toggle resets position)
- [[Feature: Simplify New Game Menu]] — Online button creates a room immediately; Vs Friend renamed to Join A Game (join-only flow); redundant Create Room button removed
- [[Feature: Simplify Friend Modal]] — Play with Friend modal stripped to Create Room + Join only; camera mode moved to lobby panel (Board Face / King Cam / No Cam)
- [[Feature: Lobby Name Fix]] — board is now flipped to the player's colour on lobby entry, so name changes display at the correct position (opponent's slot at top, own slot at bottom)
- [[Feature: Lobby Button Redesign]] — lobby setting controls have labels removed, uniform 36px height, full-width layout, and updated text (Chess/Chess960, I am White/I am Black, Board - Face/King - Cam/Split Cam/No-Cam; TC shows full name like "Rapid 5+0")
- [[Feature: Video Call Mode]] — live peer-to-peer video calling during matches using WebRTC
- [[Feature: Video Board Squares]] — camera feeds displayed as a mosaic across the board (white player on light squares, black player on dark squares)
- [[Feature: King Cam Mode]] — each player's webcam face appears inside their king piece on the board, framed by a crown portrait SVG with circular face window; cycling button selects Board Face / King Cam / No Cam
- [[Feature: Split Cam]] — camera mode where the left half of the board shows white player's live feed and the right half shows black player's; board color tints indicate whose turn it is (renamed to "Side / Side")
- [[Feature: Horizontal Split Cam]] — Top / Bottom cam mode: local player's feed always on bottom half, remote player always on top; complements the existing Side / Side mode
- [[Feature: Tile Cam]] — each of the 64 board tiles shows its own complete camera feed; white player fills all light squares, black player fills all dark squares (like 32 small monitors per colour)
- [[Feature: Split-Cam Color Fix]] — fixes camera feeds vanishing in Side by Side / Top-Bottom modes when board is re-oriented due to a color preference change in the lobby
- [[Feature: Multiplayer Reconnection]] — auto-reconnect with exponential backoff, heartbeat monitoring, and connection status indicators
- [[Feature: Reconnect Move Replay Fix]] — fixes "Invalid move" crash on reconnect; board and move strip now restore correctly after reconnection
- [[Feature: WS Reconnect Game Fix]] — resilient reconnect when server can't find session in room map; client retries joinRoom before giving up
- [[Feature: Reconnect Board Reset Fix]] — clears stale move strip entries and restores pre-game CSS state on reconnect; dynamic disconnect grace period (clock-based for timed games, 10 min for untimed)
- [[Feature: Lobby Reset Fix]] — guards against mid-game board reset when lobby_joined arrives during an active game; preserves game state on reconnection edge cases
- [[Feature: Post-Game Shared Review]] — synchronized post-game review with shared navigation, peer annotation arrows, and collaborative analysis
- [[Feature: Video Feed Color Tint]] — board-colored tint overlay on video feeds indicating whose turn it is (10% active, 30% waiting)
- [[Feature: Face Tracking Video Centering]] — real-time face detection (MediaPipe) centers and normalizes faces on the board; white offset left, black offset right
- [[Feature: Remove Video Overlay]] — removed floating video overlay and camera preview modal; video controls (mic, camera, end-call) moved to a "Video Call" section in settings panel, visible only during active calls
- [[Feature: WebRTC ICE Fix]] — ICE candidate queuing prevents race-condition drops; dynamic TURN server config for NAT traversal
- [[Feature: Cropped Video Stream]] — face-tracked 480×480 canvas stream transmitted over WebRTC; local-only face tracking; both players see identical output regardless of board size
- [[Feature: Video Chat Reliability]] — Chrome-compatible face tracking, race condition fix for remote stream on joiners, face tracking fallback, iOS Safari play() fix
- [[Feature: WebRTC ICE Race Fix]] — ensures TURN servers are always fetched before RTCPeerConnection is created in handleOffer(); fixes no-opponent-video on mobile/NAT connections
- [[Feature: Cam Button Lobby Sync]] — cam mode button changes sync between both lobby players in real time; video display and WebRTC track switch correctly on both ends
- [[Feature: Video Reconnection]] — automatic ICE restart when WebRTC drops mid-game; exponential backoff up to 5 attempts; remote track mute/unmute/ended detection for iOS camera interruptions
- [[Feature: Active Games & Pending Challenges]] — view unfinished games and pending challenges in the Live tab with rejoin and cancel actions
- [[Feature: Public Lobby List]] — "Players ready and waiting for a game" panel below the chess board auto-polls every 15s for public lobbies; players can join with one click without the New Game wizard
- [[Feature: Open Games Listing UI]] — redesigned open games panel: CTA title, larger rounded cards, bigger text, green outlined Join button
- [[Feature: Public Lobby Default]] — new online games are open to the public by default; globe icon (🌐) in the lobby bar is active when you create a room
- [[Feature: Combat Animations]] — dramatic capture animations with sprite effects

## AI System
- [[Feature: AI Engine Selection]] — per-side engine selection with 4 backends (Stockfish, Fairy-Stockfish, Lozza, Random)
- [[Feature: AI Opponents]] — Stockfish WASM engine with configurable ELO per side
- [[Feature: AI vs AI]] — watch two AI opponents play each other
- [[Feature: Stockfish Version Display]] — dynamic engine name and version from UCI handshake
- [[Feature: AI Lobby Names Fix]] — board flips when user plays Black vs AI; engine name shown immediately (before load) so stale multiplayer names never appear; "Start" button replaces "Ready" in AI context

## Time Controls
- [[Feature: Time Controls]] — preset and custom time controls with increment support
- [[Feature: Custom Time Controls for Friend Games]] — set any minutes+increment when creating a friend game; supports time odds (different time per player) with correct clock assignment after random color flip
- [[Feature: Timer Instant End Fix]] — board is immediately disabled when a player's clock reaches 0:00, preventing any extra move after timeout
- [[Feature: Clock Timeout Fix]] — closes four race conditions where moves could still complete after timeout (drag-drop, in-flight animations, queued premoves, multiplayer 0ms clock window)
- [[Feature: TC Odds You Opponent Labels]] — custom TC modal shows "Your time" / "Opponent's time" instead of "White minutes" / "Black minutes" when opened from the multiplayer lobby
- [[Feature: Odds Default Time]] — odds mode defaults to 2min (you) vs 5min (opponent) instead of 10/5
- [[Feature: Odds TC Player-Relative Refactor]] — refactored entire odds time control system from color-based (white/black) to player-relative (creator/opponent) naming; removed swap hack; context-dependent labels per game mode
- [[Feature: Odds Lobby TC Shortcut]] — "Odds..." added as a direct option in the lobby time control dropdown; opens the custom TC modal with "Different time per player" pre-checked

## Player Management
- [[Feature: Player Configuration]] — editable names, player type toggling, ELO display
- [[Feature: Player Name Cache]] — player name cached in localStorage, pre-fills automatically on return
- [[Feature: Multiplayer Player Bar Fix]] — player name bars reposition to match the flipped board when playing as black; "You" always appears adjacent to your pieces
- [[Feature: Multiplayer Name Editor]] — click own name to edit display name with real-time broadcast; opponent name and player icons blocked during live games

## Visual Customisation
- [[Feature: Art Styles]] — piece design themes (Classic, Staunton, Gothic, Chessmaster)
- [[Feature: Chessmaster Art Style]] — SNES Chessmaster pixel art sprites with transparent backgrounds
- [[Feature: Chessmaster 3D Piece Rendering]] — Chessmaster pieces scaled 2x and depth-sorted for an isometric 3D look
- [[Feature: Board Tint Opacity]] — adjustable tint overlay opacity for video board mode (0-100%, default 75%)
- [[Feature: Move Animations]] — smooth piece movement and last-move highlighting

## Game History
- [[Feature: Game Browser]] — browse and filter local and public game history
- [[Feature: Game Review Filters]] — two-tier filter controls (quick row + advanced panel) for narrowing game history by ownership, status, time control, player, result, and more
- [[Feature: Replay Viewer]] — step-through game playback with clock reconstruction
- [[Feature: Review on Main Board]] — replay saved games directly on the full-size main board
- [[Feature: Move Strip Drag Scroll]] — click-and-drag scrolling for replay move history strips

## Analysis
- [[Feature: Post-Game Summary]] — chess.com-style summary screen with per-player accuracy and 10 move classification types; auto-triggers after every game
- [[Feature: Multiplayer Game Summary Fix]] — coordinate-based move replay in `buildMultiplayerGameRecord` prevents "Invalid move" crash and blank game summary after multiplayer games
- [[Feature: Progressive Game Summary]] — counts and accuracy populate live as each move is analyzed, with grey-and-flash animation on change
- [[Feature: Game Summary Move Time Stats]] — tap the timing row in the post-game summary to cycle through 5 per-player stats: avg, median, longest, shortest, total moves
- [[Feature: Board Analysis]] — Stockfish-powered post-game analysis with move classification, accuracy, and critical moments
- [[Feature: Arrow Overlays]] — SVG arrow overlays for engine best-move visualization (blue) and user annotations (red)
- [[Feature: Evaluation Bar]] — vertical evaluation bar showing which side is winning, with live eval during play and full analysis in review
- [[Feature: Analysis Controller]] — refactored analysis display logic from app.js into dedicated AnalysisController ES6 module with shared constants
- [[Feature: Settings Controller]] — all settings panel logic extracted from app.js into a dedicated SettingsController ES6 module; ~450 lines removed from app.js
- [[Feature: Replay UI Below Board]] — consolidated replay/analysis controls into live-move-bar below the board; removed duplicate `#replay-controls` section that appeared above the board

## Navigation
- [[Feature: URL Routing]] — hash-based URL routing for shareable game links and browser back/forward navigation

## Persistence
- [[Feature: Local Storage]] — local-first game persistence with automatic save
- [[Feature: Server Sync]] — background synchronisation with chess-api server
- [[Feature: Multiplayer Move Logging]] — multiplayer games persist all moves to local database for replay, game browser history, and server sync

## Automation
- [[Feature: Blogging Agent]] — automated weekly development blog posts via GitHub Actions and Anthropic API

## User Management
- [[Feature: User Accounts]] — local auth, user profiles with Glicko-2 ratings, friends, settings sync, and game claiming
- [[Feature: Game History Multi-Select Filter]] — result filter in game history is a multi-select dropdown; abandoned games hidden by default
- [[Feature: Account Name as Player Name]] — multiplayer name inputs auto-populate with the account's display name when signed in

## Observability
- [[Feature: Game Error Reports]] — client-side diagnostic event collector for debugging WebRTC video, JS errors, and game lifecycle issues in production
- [[Feature: Issue Flag Button]] — soft-red flag icon in multiplayer games; users can report issues with category checkboxes and a description; supports multiple reports per game
- [[Feature: Lobby Issue Flag]] — ⚑ issue report button in the waiting room (while waiting for opponent) and in the lobby panel (once both players connect)
- [[Feature: Lobby Diagnostics Report]] — diagnostic events are flushed with the room code immediately on lobby setup; lobby-only sessions appear in the diagnostics dashboard nav even if no game starts
- [[Feature: Connection and Video Logging]] — 12 new diagnostic events covering WS reconnect attempts, heartbeat timeouts, room-lost errors, camera acquisition/denial, video call lifecycle, and ICE reconnect; critical failures flush immediately
- [[Feature: Camera and Connection Diagnostics]] — 6 new diagnostic events for cam mode changes, local/remote stream assignments to displays, video errors, opponent reconnect, and local track end; fixes silent `updateLocalStream` failure and king-cam rematch color swap
- [[Feature: TURN Server Diagnostics]] — records which TURN provider (Cloudflare, Metered, HMAC, STUN-only) is used in `ice_servers_config` diagnostic events; displayed on the diagnostics dashboard
- [[Feature: Track Ended Reason]] — `local_track_ended` events now include a `reason` field (`user`, `muted`, `visibility`, `ended`) to diagnose camera drops, especially on iOS Safari; also adds a distinct `local_track_muted` event
- [[Feature: Waiting Board Fade]] — board fades to 30% opacity and locks interaction immediately when a room is created, matching the lobby behaviour; clears automatically when a new local game is started
- [[Feature: Diagnostics Dashboard]] — client-side diagnostics dashboard at `/dashboard` with dark theme UI; displays session events, WebRTC summaries, game navigation, category filters, and issue reports
- [[Feature: Video Lobby Fix]] — guards against duplicate WebRTC signaling that caused video/audio to fail in the lobby; server prevents duplicate `video_start` broadcasts, client prevents redundant `startCall()` and rejects stale SDP answers

## UI & Settings
- [[Feature: Captured Pieces]] — captured pieces display with material advantage indicator
- [[Feature: Settings Panel]] — bottom sheet overlay with Game, Players, and Display sections
- [[Feature: Sound Effects]] — piano sound feedback for moves, captures, check, and game events
- [[Feature: Volume Controls]] — separate Game Sounds and Voice volume sliders in settings (0–100%, persists across reloads)
- [[Feature: New Game Menu]] — multi-step wizard for starting games: opponent selection, time control categories, game settings
- [[Feature: Responsive Design]] — mobile, tablet, and desktop layout support
- [[Feature: Safari CSS Fix]] — cross-browser layout compatibility fix for Safari
- [[Feature: Safari Module Cache Fix]] — bumps browser.js import version to ?v=4, fixing stale Safari module cache that caused empty board and gameBrowser.setMultiplayerClient error
- [[Feature: Review Analysis Bug Fix]] — suppress error dialog during multiplayer shared post-game review
- [[Feature: Result Format Standardization]] — standardize game results to chess notation, fixing wrong winner in timeout modal
- [[Feature: Archive Browser]] — navigate to previous deployed versions

- [[Feature: Deployment Status Page]] — real-time deployment progress page with step-by-step status, history, and auto-redirect
- [[Feature: Deploy Script Git Reset]] — deploy script uses `git fetch + reset --hard` to prevent failures when production has local modifications

- [[Feature: Friendly New Game Button]]
- [[Feature: Video Toggle Style]] — Chess960 and Board-Face toggle buttons in new game menu with full multiplayer chess960 support
- [[Feature: Board-Face Default On]] — Board-Face enabled by default when starting online or friend multiplayer games
- [[Feature: Waiting Lobby Settings]] — inline lobby panel opens immediately when host creates a Friend game; TC and Variant (Chess960) configurable while waiting for opponent; settings persist when opponent joins
- [[Feature: Waiting Lobby Share Button]] — room code displayed as a single full-width copy button; clicking copies the share URL; Cancel button removed for a cleaner waiting state
- [[Feature: Public Lobbies]] — hosts toggle a globe button to make their waiting room discoverable; other players see public rooms in the Play with Friend menu and can join with one click
- [[Feature: Waiting Room Color Pick]] — host can choose I am White / I am Black / Random Color in the waiting room; board flips live to preview the perspective; color preference is honoured when opponent joins
- [[Feature: Lobby Player Names]] — board shows "You"/"Opponent" immediately in the waiting room and lobby, matching in-game display; opponent's actual name shown if set via name-change
- [[Feature: Resign on New Game]] — clicking New Game during an active multiplayer game prompts to resign; confirms resign, disconnects, and opens the new game menu
- [[Feature: Exit Current Game]] — after confirming resign/abandon, the new game menu shows a red "Exit Current Game" button; clicking it resets the board to a fresh start state without starting a new game
- [[Feature: Hard Reset]] — consolidated cleanup that fully resets game state, network, video, and UI when exiting multiplayer; preserves settings and account
- [[Feature: Exit Game Button]] — New Game button contextually becomes a red "Exit Game" button during online games, lobbies, waiting rooms, post-game summaries, and shared replays; clicking confirms and exits cleanly to a fresh local game
- [[Feature: Extract Replay Controller]] — extracted ~500 lines of replay-mode code from app.js into ReplayController ES6 class module; pure refactor with dependency injection callbacks for analysis integration
- [[Feature: Extract LiveMoveBar]] — extracted ~320 lines of live move bar and live review logic from app.js into LiveMoveBar ES6 class module; pure refactor with dependency injection and onExitReview/onNeedEval callbacks
- [[Feature: Extract UIController]] — extracted 14 UI functions and 4 state variables from app.js into UIController ES6 class; app.js reduced from 2,690 → 2,246 lines
- [[Feature: Lobby Performance]] — diff-based lobby list rendering, event-driven dev mode check, idle-aware database sync, and reduced polling overhead
- [[Feature: Lobby Icon Elo Reset Fix]] — resets player icons to 🌐 and hides elo bars when entering a multiplayer lobby after an AI game; also fixes name swap when switching colours in the lobby
- [[Feature: Connection Status in Lobby]] — connection status label (Connected, Reconnecting, Opponent disconnected) now appears inside the lobby panel as well as during active games
- [[Feature: Game Title/Status in Waiting Room & Lobby]] — header status bar shows "Hosting · 5+0" in the waiting room and "vs Name · 5+0" in the lobby; updates live as settings change; browser tab title mirrors the state
- [[Feature: Per-Player Connection Status]] — two separate inline connection dots, one next to each player's name; visible in waiting room (host only), lobby, and in-game; non-connected states show text label + colored dot (e.g. `Disconnected ●` in red)
- [[Feature: Rematch Fix]] — rematch button text resets to "Rematch" on every game-over; each rematch creates a fresh room with a new ID and clean state
- [[Feature: Open Game Names]] — open game labels show the host's actual name (fallback: "Opponent"); name changes update in real-time; camera mode shown as suffix when active
