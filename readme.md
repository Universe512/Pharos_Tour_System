# Museum Tour Lighting Control System

## Executive Summary

This system turns the Pharos controller into a smart tour traffic manager for museum and mine-style timed tours. It does more than run lighting cues. It helps prevent groups from entering occupied spaces, gives guides a simple tablet interface, gives supervisors a live operations dashboard, and keeps the tour configuration editable as routes, zones, gates, cues, and safety rules change.

The goal is simple: guides should not need to understand the technical logic behind the scenes. They should only see what they need in the moment: choose a tour, request entry, move through cues, and finish the tour. The controller handles the zone ownership, stop/go lights, shared-space conflicts, pending entry behavior, cue tracking, and resets.

Supervisors get a separate dashboard for the bigger picture. They can see active tours, zones, resources, locks, and gates, and they can step in when the real world needs an override.

## The Big Problem This Solves

Timed tours often have multiple groups moving through the experience at the same time. That creates operational risks:

- One group may try to enter a zone that is already occupied.
- Two tours may share the same physical space at different points in their route.
- A shared space, such as the Chasm, may be used more than once in one tour.
- A guide may accidentally skip cues or request entry too early.
- A supervisor may need to recover the system after an unusual guest flow or operational issue.
- Changes to the route, zones, cues, or gates should not require rewriting the system from scratch.

This system is designed around those realities.

## Main Components

### 1. Pharos Lua Tour Controller

The Lua controller is the brain inside the Pharos Designer controller. It tracks tour state, zone occupancy, cue progress, stop/go light behavior, pending requests, shared resources, tour locks, supervisor overrides, and reset timing.

It receives commands from soft triggers and updates the system state inside Pharos.

### 2. Guide Tablet UI

The guide UI is a simple web page hosted from the Pharos controller. It is designed for tablet use and hides the technical details from guides.

Guides log in with a PIN, choose their name, choose a tour, and then use a small number of large buttons to operate the tour.

### 3. Supervisor Tablet UI

The supervisor UI is a separate dashboard view. It gives supervisors a live overview and manual controls for exceptions.

Supervisors can see active tours, occupied zones, gates, shared resources, locks, current cue numbers, and light overrides.

### 4. Configuration Builder

The builder is a visual configuration tool that helps create the Lua and HTML configuration blocks. It is meant to reduce hand-editing, avoid typing mistakes, and make future route changes easier.

It lets a user define zones, subzones, cues, gates, locks, guide names, settings, and tours, then export the full configuration.

## How the Pieces Work Together

The system uses the Pharos controller as the single source of truth. The guide tablets and supervisor tablets do not decide whether a group is allowed into a space on their own. They ask the controller, and the Lua controller checks the current tour state before answering.

In plain language, the flow works like this:

1. A guide logs in with a PIN and selects their name.
2. The guide selects the tour they are leading.
3. The UI creates a readable tour ID using the tour prefix, guide name, and start time.
4. When the guide requests entry, the tablet sends the request to the Pharos controller.
5. The Lua controller checks whether the destination zone, shared resources, route locks, and turnover resets are ready.
6. If entry is allowed, the correct stop/go light turns green for a configured amount of time.
7. If entry is not ready yet, the system can run a pending signal, such as a flashing red timeline, and automatically grant entry when the space becomes available.
8. The guide steps through cues manually.
9. The supervisor dashboard keeps watching the same controller state and can step in if needed.

This keeps the guide experience simple while still allowing the controller to enforce the more complicated safety and traffic rules behind the scenes.

## Included System Files

The system is split into a few files so each part has a clear purpose:

- `museum_tour_controller.lua` is the Pharos Lua controller logic. This is where the tour rules, state tracking, entry checks, cues, locks, pending requests, resets, and supervisor commands run.
- `tour_control_ui.html` is the tablet web interface for guides and supervisors. It is hosted from the Pharos controller web server.
- `tour_config_builder.html` is the visual builder used to create and update configuration without manually writing every section.
- `tour_build.json` stores the builder model so the configuration can be reloaded and edited later.
- `SYSTEM_FEATURES.md` is this feature overview document.

## Pharos Soft Trigger Integration

The web UI communicates with Pharos through soft triggers. Instead of creating a separate soft trigger for every possible button, zone, cue, lock, and tour, the system uses a dispatcher approach.

That means one command path can carry different instructions by sending values such as:

- The command being requested, such as entry, cue forward, reset zone, or supervisor status.
- The active tour ID.
- The related zone, gate, or lock ID.
- A request ID so the UI can match the controller response to the button press.

This is important because the final system may have many tours, zones, gates, cues, and supervisor controls. A dispatcher keeps the Pharos setup practical and scalable instead of requiring a large number of separate soft triggers.

## Guide Experience

### PIN Login

Guides log into the controller with a PIN. The username can be built into the UI configuration, so the guide only needs to enter a number.

The UI also includes session keepalive and automatic re-login support. If the controller session expires, the UI can silently refresh the session using the PIN entered for that browser session.

### Guide Name Selection

After login, the guide can select their name from a configured list.

This name becomes part of the generated tour ID, making the active tours easier to understand for supervisors.

Example tour ID:

```text
BI-SarahH:11:30
```

That means:

- `BI` is the tour prefix.
- `SarahH` is the guide.
- `11:30` is the tour start time.

### Active Tour Overview

Before starting a tour, the guide sees a simple active-tour overview.

For example:

```text
Active Big Impact Tours: 1
Active Mine Tours: 2
```

This gives the guide awareness of current activity without making them read a full operations dashboard.

### Simple Tour Selection

The guide chooses from configured tours such as:

- Big Impact Tour
- Mine Tour

Once the tour is selected, the UI generates the tour ID automatically. The guide does not manually choose a group number.

### Large Tablet-Friendly Controls

During the tour, the guide sees only the main controls they need:

- Request Entry
- Go Back
- Go Forward
- Reset Zone
- Force End Current Tour

The UI dynamically understands where the group is in the route. The guide does not manually choose zones or gates during normal operation.

### Request Entry

When the guide requests entry, the controller checks whether the next zone is available.

The system checks:

- Is the zone already occupied?
- Is a shared resource already in use?
- Is the zone still in turnover/reset?
- Does a route-wide tour lock block entry?
- Is this tour allowed through that gate?

If entry is allowed, the controller grants entry and turns the appropriate stop/go light green.

If entry is denied, the guide does not move forward in the UI.

### Entry Pending

If a guide requests entry while the zone is not ready, the system can put that request into a pending state.

In that state:

- The stop/go light can flash red using a configured pending timeline.
- The guide UI shows that entry is pending.
- The guide does not need to request entry again.
- When the zone becomes ready, the system automatically grants entry and turns the light green.

This is helpful when groups are close together but the next space is almost ready.

### Timed Green Lights

When a gate is granted green, it only stays green for a configured amount of time.

This keeps all lights normally red unless a guide has requested entry and the system has approved it.

Benefits:

- Guides must request permission before moving.
- Guests do not see stale green lights.
- The system returns to a clear stop state automatically.

### Cue Control

Each zone can have cues that the guide steps through manually.

The guide uses:

- Go Forward
- Go Back

The UI shows:

- Current cue
- Current subzone, if applicable
- Next subzone, if applicable
- Next cue name
- Previous cue name

If a zone has no cues, the UI displays:

```text
No Cues in zone
```

If the group has entered a zone but no cue has been started yet, the UI displays:

```text
Zone Entry Cue
```

### Preventing Accidental Cue Skips

The Request Entry button can be blocked until the guide reaches the end of the current zone's cue list.

For zones with subzones, the guide must reach the last cue of the last subzone before requesting entry into the next major zone.

This helps prevent guides from accidentally skipping show moments.

### Subzones Inside a Master Zone

Some zones are large master zones with smaller internal subzones.

Example:

```text
1950's
  - 1950's area
  - Scooptram
```

The system treats the master zone as one occupied space. Another group cannot enter the master zone while any subzone is occupied.

The guide does not need to request entry between subzones. They own the master zone, so they simply step through the subzone cues.

### Tour-Specific Cues

Different tours can use the same physical zones but have different cues.

For example, Big Impact and Mine Tour may both use Dry or Chasm, but their cue lists can be different.

The Lua configuration supports tour-specific cue sets based on the tour ID prefix.

### Cue Names and Fade Times

Cues can have readable names for the guide UI.

Cues can also include:

- Scene number
- Timeline number
- Optional fade time

If a cue has its own fade time, the controller uses it. If not, it falls back to the global release fade setting.

### Force End Current Tour

The guide UI includes a force-end option.

This is used when the guide needs to end the current tour from the tablet. It releases the current backend zone for that tour and returns the guide to tour selection.

This is different from simply leaving the page. It properly releases the controller state.

## Supervisor Experience

### Live Operations Dashboard

The supervisor view shows:

- Total active tours
- Gates that are not red
- Zone occupancy
- Current cue number per zone
- Turnover/reset status
- Shared resource status
- Tour lock status
- Gate status
- Supervisor light overrides

This turns the supervisor tablet into a live control room view.

### Auto Refresh

The supervisor dashboard can auto-refresh every 2 seconds.

This is controlled by an Auto Refresh switch. When enabled, the dashboard continuously updates without the supervisor pressing refresh.

### Active Tour Visibility

The supervisor can see which tour is in which zone.

Tour IDs include the tour prefix, guide name, and time, making it easier to identify the group.

Example:

```text
BI-SarahH:11:30
```

### Manual Move Guide

If a guide tablet and backend ever get out of sync, or if real-world operations require a correction, the supervisor can manually move a guide to a new zone.

The Move Guide control appears directly on occupied zone rows.

The supervisor can:

1. Find the active tour in the Zones section.
2. Choose the destination zone.
3. Press Move Guide.

The backend moves the tour to the selected zone and resets the cue to the zone entry state. The guide tablet then updates automatically from status sync.

The system prevents unsafe moves into zones or shared resources that are already held by another group.

### Reset Zone

A supervisor can reset a zone's scene back to its configured initial state.

This does not clear occupancy, resources, or locks. It is intended for visual recovery.

The guide UI automatically syncs back to the controller's cue position after a supervisor reset, avoiding mismatches between the tablet and backend.

### Release Zone

A supervisor can manually release a zone.

This clears the zone's occupancy and related resources for that zone.

It is useful when a group has physically moved on but the system still thinks they are in that space.

### Reset Entire Tour System

Supervisors can reset the full system.

This clears:

- All zone occupancy
- All shared resources
- All tour locks
- All cue indexes
- All turnover state
- All stop/go lights back to red

This is the emergency clean-slate option.

### Gate View

The supervisor dashboard shows all configured gates using readable gate names.

Each gate row shows:

- Gate name
- Current status
- Set Green
- Release / Red

Gate statuses include:

- Red
- Green
- Pending
- Override

### Supervisor Gate Override

A supervisor can manually set a gate green.

When this happens, the gate row is highlighted as an active override. This makes it clear that the gate is not green because of normal tour automation.

The override remains visible until the supervisor releases the gate back to red or a normal entry action clears it.

### Tour Lock Controls

Tour locks can be manually set or cleared from the supervisor UI.

This allows the supervisor to correct special cases where a route-wide lock needs to be adjusted.

For example, Big Impact can use a lock that prevents a second Big Impact group from entering Chasm while another Big Impact group is still active in the route.

The supervisor can:

- Set a lock to an active tour
- Clear a lock

## Safety and Traffic Control Features

### Zone Occupancy

Each zone can only be occupied by one group at a time unless specifically configured otherwise.

When a group enters a zone, the backend records that group as the occupant.

When the group leaves, the backend releases that zone.

### Shared Resources

Some spaces appear more than once in a route or are shared by different route segments.

For example, the Chasm may be used when entering and again when leaving.

The system supports shared resource locks so that different zones can refer to the same physical space.

This prevents situations such as:

- One group entering Chasm while another is leaving through Chasm.
- A group entering an Exit/Entrance shared space while another group is already there.

### Route-Wide Tour Locks

Tour locks protect larger route conflicts that are not just about one zone.

Example:

Big Impact groups may not be allowed to go down into Chasm if another Big Impact group is still on the tour, because they would clash later and cannot easily return.

A tour lock can be configured to:

- Reserve when a group enters a certain zone
- Release when that group reaches another zone

This allows the system to enforce high-level operational rules.

### Configurable Gate Conflicts

Stop/go lights are configured as gates between zones.

A zone does not need to have its own light. The gate controls the light for the movement from one zone to another.

This supports real layouts where the light is at the previous zone's exit rather than inside the destination zone.

### Pending Entry Logic

If a guide requests entry and the zone is not ready, the system can keep the request pending.

When the blocking condition clears, the system automatically grants entry.

This avoids repeated button pressing and gives a clear red flashing signal while waiting.

### Turnover Reset

When a group leaves a zone, the system can wait for a configured turnover hold time before resetting that zone to its initial scene.

This prevents the lights from snapping back too quickly while guests may still see the space.

Access into the zone can be blocked until that reset is complete, making the reset the true unlock point.

Manual supervisor resets do not act as automatic unlocks.

### All Lights Normally Red

The system is designed so gates normally return to red.

A green light is temporary and intentional. It happens only after:

- The guide requests entry.
- The backend approves the request.
- The gate is granted green for a configured hold time.

This creates a clear operational rule: guides ask before moving.

## Current Tour Examples

### Big Impact Tour

The Big Impact route includes:

```text
Dry
Chasm Entry
New Drift
Chasm Exit
Giftshop
```

Important Big Impact behaviors:

- Chasm is used as a shared space.
- Big Impact can have route-wide locks to prevent another Big Impact group from entering before the prior group has cleared the critical route.
- New Drift can contain internal show subzones and named cues.

### Mine Tour

The Mine Tour includes spaces such as:

```text
Dry
Chasm Entry
Mine Entrance
1800's
1950's
Modern Drills
Rockbreaker
Mine Exit
Giftshop
```

Important Mine Tour behaviors:

- It can support multiple groups because the route has more separated gates and zones.
- Some master zones can contain subzones.
- Entrance and Exit style shared spaces can be protected using shared resources.

## Configuration Builder Features

The builder is designed to make the system maintainable without constantly hand-editing Lua and HTML.

### Zone Builder

The builder can define:

- Zone ID
- Display name
- Shared resources
- Turnover hold time
- Initial state scene or timeline
- Internal subzones
- Default cues
- Tour-specific cues

### Subzone Builder

Subzones can be created inside a master zone.

Each subzone can have cue names and cue playback settings.

Subzone cues can include:

- Cue name
- Scene number
- Timeline number
- Fade time

### Cue Builder

Cues can be built with:

- Friendly cue name
- Scene number
- Timeline number
- Optional fade time

The guide UI displays cue names, while Lua uses the scene/timeline/fade values for playback.

### Gate Builder

Gates can be configured with:

- Gate ID
- Gate name
- From zone
- To zone
- Allowed tour prefixes
- Green hold time
- Go signal
- Stop signal
- Pending signal

Gate names are used on the supervisor dashboard.

### Lock Builder

Tour locks can be configured from dropdowns to reduce user error.

Locks can reserve and release based on:

- Gate entry
- Zone entry

The builder prevents ambiguous combinations where both gate and zone fields would conflict.

### Tour Builder

Tours are built from the configured zone library.

This means zones are created once, then selected inside each tour route.

The builder can sync:

- Zone names
- Cue names
- Internal subzones
- Route stops

### Settings

The builder includes system-wide settings such as:

- Guide username
- Supervisor username
- Guide name list
- State backend
- State slot prefix
- Log level
- Global release fade
- Signal fade
- Recent event limit
- Default green hold time
- Default turnover hold time
- Auto-exit previous zone behavior

### Export

The builder can export:

- Full Lua `Tour.CONFIG`
- Lua zones
- Lua gates and locks
- HTML UI configuration
- Builder JSON

The Full Lua CONFIG export is meant for easy copy and paste into the Lua controller file.

## Reliability Features

### Bidirectional Status Sync

The guide UI does not rely only on its own button presses.

It polls the backend and syncs with controller status. This means if a supervisor changes the backend, the guide UI can update automatically.

Examples:

- Supervisor resets a zone cue.
- Supervisor moves a guide to a new zone.
- Supervisor releases a zone.

### Controller Event Polling

When the guide sends a command, the UI waits for the controller's result.

This prevents the UI from moving forward if the backend denied the request.

### Session Keepalive and Re-Login

The UI includes keepalive support so the Pharos web session does not expire during normal use.

If Pharos still expires the session, the UI can silently re-authenticate using the PIN entered for that browser session.

The PIN is stored only in browser session storage, not permanent local storage.

### Safe Handling of Stale Status

After a cue switch, the UI briefly pauses backend reconciliation to prevent a stale status poll from momentarily bouncing the guide backward to the previous cue.

This keeps the guide screen steady during fast cue operations.

## Why This Is Valuable

### For Guides

- Fewer buttons.
- Less chance of choosing the wrong zone.
- Clear request/entry workflow.
- Cue names are visible.
- The UI follows the selected tour automatically.
- The guide does not manage group IDs manually.

### For Supervisors

- Live view of the whole operation.
- Clear active-tour counts.
- Manual recovery tools.
- Gate override visibility.
- Tour lock controls.
- Ability to move a guide in the backend when needed.

### For Operations

- Prevents unsafe group overlap.
- Handles shared spaces and route conflicts.
- Keeps lights normally red.
- Supports timed green signals.
- Supports pending entry behavior.
- Makes unusual cases recoverable without restarting everything.

### For Future Changes

- Tours, zones, gates, cues, locks, guide names, and settings are configurable.
- The builder reduces typing mistakes.
- Subzones and tour-specific cues support complex routes.
- The system can grow as the tour operation grows.

## Plain-Language Feature List

- Guide PIN login
- Supervisor PIN login
- Guide name selection
- Automatic tour ID generation
- Active tour count overview
- Smart tour selection
- Request-entry workflow
- Stop/go light control
- Timed green light behavior
- Pending entry with flashing red timeline support
- Automatic entry grant when pending zone becomes available
- Zone occupancy tracking
- Shared-resource conflict tracking
- Route-wide tour locks
- Manual cue forward/back controls
- Cue names in the guide UI
- Subzone support inside master zones
- Tour-specific cue lists
- Per-cue scene/timeline/fade support
- Initial zone state scenes
- Delayed turnover reset
- Manual guide force-end
- Supervisor dashboard
- Supervisor auto-refresh
- Supervisor zone reset
- Supervisor zone release
- Supervisor full-system reset
- Supervisor gate green override
- Supervisor gate release/red
- Supervisor override highlighting
- Supervisor manual guide move
- Supervisor set/clear tour locks
- Friendly gate names
- Session keepalive
- Silent session re-login
- Configuration builder
- Full Lua configuration export
- HTML UI configuration export

## Final Positioning

This system is best understood as a tour safety and show-control layer on top of Pharos.

It keeps the guide interface simple while allowing the backend logic to be sophisticated. It protects occupied spaces, coordinates shared zones, supports timed tours with multiple groups, and gives supervisors the tools they need to recover from real-world situations.

The result is a smoother guest experience, less guide confusion, fewer operational conflicts, and a system that can grow as the museum's tours evolve.
