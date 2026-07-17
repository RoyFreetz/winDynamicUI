# winDynamicUI

A Windows Dynamic Island UI  displays music playback, notifications, download progress, alarms, and OneDrive sync at the top of the screen. Supports dual-state display with fluid non-linear transition animations.

---

## Features

### Music Playback
Displays current track title, artist, album art, and playback controls (play / pause / next / prev) in a sleek pill-shaped overlay.

### Notifications
Shows system and app notifications with icon, title, and summary  auto-dismisses with a smooth collapse animation.

### Download Progress
Real-time download progress bar with filename, speed, and percentage for browser and system downloads.

### Alarm Reminders
Alarm and reminder pop-ups with title, time, and quick-dismiss or snooze actions.

### OneDrive Sync Progress
Displays OneDrive file sync status  syncing, completed, or error  with file name and progress indicator.

### Dual-State Display
Two independent info cards can appear simultaneously, side-by-side or stacked, each with its own lifecycle and animation state.

### Fluid Non-Linear Animations
All expand, collapse, and transition animations use custom spring/easing curves for a natural, iOS Dynamic Island-like feel  no rigid linear transitions.

---

## Getting Started

### Prerequisites
- Windows 10 (1903+) or Windows 11
- - .NET 8.0 Runtime
  - - (Optional) OneDrive installed for sync progress support
   
    - ### Installation
   
    - ```bash
      git clone https://github.com/RoyFreetz/winDynamicUI.git
      cd winDynamicUI
      dotnet restore
      dotnet build
      dotnet run
      ```

      ---

      ## Architecture

      ```
      winDynamicUI/
       src/
          Core/         # State machine, event bus, lifecycle manager
          UI/           # WPF/WinUI overlay window, animation engine
          Providers/    # Playback, Notification, Download, Alarm, OneDrive
          Animations/   # Non-linear spring & easing animation helpers
       assets/           # Icons, fonts, demo GIFs
       README.md
      ```

      ---

      ## Contributing

      Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

      ---

      ## License

      MIT License (c) 2026 RoyFreetz
