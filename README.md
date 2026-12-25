# Slate for Windows

A video editor you can use by hand, or by asking Claude Code or Codex.

**[Download the latest version](../../releases/latest)**: get `Slate-for-Windows.zip` and unzip it. `Slate-video-skills.zip` is optional. It teaches your assistant to plan, cut and finish a video; the same guides are in [skills](skills).

## What you need

- Windows 10 or 11, 64-bit.
- FFmpeg, a free video tool. Setup offers to install it for you.
- Claude Code or Codex, if you want an agent to edit with you.
- No graphics card is required. A recent NVIDIA card makes exports faster.

## Set up

1. Unzip `Slate-for-Windows.zip` somewhere it can stay, such as Documents.
   Don't run it from inside the zip.
2. Double-click `Setup.cmd` and answer its questions.
   Windows may say it "protected your PC", because this app isn't signed.
   If you got the zip straight from the person who made it, choose
   More info, then Run anyway. If you're not sure, ask them first.
3. Close Claude Code or Codex and open it again.

## Try it

Ask your agent:

    Use Slate to open the practice film. Trim the first shot by half a
    second, show me the frame, undo it, then export the film.

Your films are kept in a folder called Slate Projects, inside your
Windows user folder. Each one has its own exports folder.

## Make something real

    Use Slate to make a 30 second video for Instagram from the clips in
    C:\Users\me\Videos\Trip. Look through them first, then tell me your
    plan before you cut.

Slate links to your clips and never changes them. Keep them where they
are while you work on the film.

## Edit by hand

Double-click `Slate.exe`, or ask your agent to open the film in Slate.
Space plays. S splits. Ctrl+Z undoes. Ctrl+I imports.
If you change a film by hand, save it, then ask your agent to take your
changes back.

## Update

Double-click `Update.cmd`, or choose Check for updates in Slate's … menu.
You can also ask your agent to update Slate. It shows what's new and asks
before it changes anything. Your films stay as they are, and the version
you had is kept in the folder called `previous version`. To go back to it,
ask your agent to undo the Slate update.

If you have 0.1.0 or 0.1.1, there is no `Update.cmd` yet. Close Slate,
download the zip once more and unzip it over the same folder, choosing to
replace the files.

## Good to know

This copy leaves out animated motion cards, isometric drawings, cutting
a person out of the background, and the offline AI model. They need
large extra parts or a separate license. Titles, layers, sound,
transitions and recording are here.

Captions need Node.js 22 or newer, and Edge or Chrome.

If Slate, the camera or the PC stops during a recording, Slate keeps what
it had. Look in `%LOCALAPPDATA%\Flatbed\Projects` for a folder called
Interrupted take, inside a folder ending in `.recordings`. You can link the
video and sound in it like any other file.

To remove Slate, run `claude mcp remove slate` or `codex mcp remove slate`, then delete this folder. Your films stay in Slate Projects.
