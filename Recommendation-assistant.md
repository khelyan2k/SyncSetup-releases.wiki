# 💬 Recommendation assistant

The **Assistant** page (sidebar, under Profiles) suggests apps for what you want to do. By default it works **100% on your PC, offline**, from the catalogue and rules: this is not AI, and no server is involved. Your questions, this PC's configuration and your list of apps never leave it.

## What you can ask

| Example | Answer |
|---|---|
| “I want to edit videos, I'm a beginner” | 3 catalogue apps ranked for your need and your PC |
| “A free app to edit my photos” | Free solutions only |
| “A free alternative to Photoshop” | The catalogue's alternatives, and a link to the **Alternatives** filter |
| “My PC is slow” | Optimization tools and the **Optimization** page |
| “What does error 0x8A15002D mean?” | The code explained, and a link to the history |
| “How do I move to a new PC?” | The right SyncSetup page, with the steps |
| “Install VLC and OBS”, “update Discord” | One card per app, its state on this PC (installed, version, update) and the matching button |
| “Connect my Bluetooth headphones” | Where and how, with a button to the right page |
| “Open settings” | A button to the page |
| “I'm looking for useful tools for Discord” | What goes with that app: Vencord, OBS… |
| “Video editing and photo editing” | Separate advice for each need |
| “Rename many files” | Beyond known needs, it searches the whole catalogue |
| “A good app” | It asks what for |

## A real conversation

It remembers what was just said: “another one”, “and free?”, “lighter”, “the second one”, “install it”, “why?”, “that I don't have yet”. It never suggests the same app twice for the same need, and says when it has nothing left to suggest.

It understands English and French, with or without accents, **even with typos** (“instal discrod”, “edit vidoes”), and preferences such as **free**, **beginner** / **expert**, **lightweight** or **open source**. Known needs: video, photo, drawing, 3D, 3D printing, programming, game development, office, streaming, audio, music, files, security, optimization, PDF, notes, screenshots, browser.

## What it shows

For each suggested app: **Why**, **Limits**, **Cost** and **This PC** — memory and graphics card are compared with what the app needs (for example, DaVinci Resolve is flagged and ranked after others on a PC with 8 GB and no dedicated graphics card). Then **App page** and **Install**.

The assistant **never does anything on its own**: an install, update or launch only starts when you click the button; **Uninstall** opens the usual confirmation. These buttons only appear when the operation is possible (app installed, update really available). It only suggests apps from the SyncSetup catalogue.

## Help

The page's **Help** tab gathers 25 topics (apps, this PC, Bluetooth, backups, SyncSetup): each explains where and how, step by step, with a button to the right page. The search tolerates typos.

## Assistant bubble

A round bubble at the bottom right of the window opens a compact chat from any page (the same conversation as the Assistant page). Drag it wherever you want: its position is remembered. **Esc** closes the chat; **Hide the bubble** removes it. To show or reset it again: **Settings › Assistant**.

If the catalogue is still loading, your question waits and gets its answer as soon as it's ready; on error, the assistant says so and offers **Try again**.

If your request isn't clear enough, it says so and suggests ideas — it doesn't make up an answer.

## Limits

Without a language model, this is a rule-based assistant with a catalogue search, not AI: it does not understand everything, and its advice is only a suggestion. Read the app page before installing.

## Language model (optional)

Off by default. In **Settings › Assistant**, you can connect a real model: **Ollama** on your PC (nothing leaves it), or **Google Gemini**, **Groq** or **OpenRouter** with your own key. These services have free plans whose limits vary: see the provider's.

Sent to the chosen provider: your question, the three before it, and the catalogue apps close to the question. Never your name, your files or your full list of apps. The key is encrypted by Windows. The model cannot start anything, and an app it makes up is removed: only real catalogue entries are shown. If it does not reply, the local answer stays.

## History

Only your **questions** are kept, on this PC (80 at most), to show the conversation again. They're never synced or exported. Turn the history off or clear it in **Settings › Assistant**, or with **Clear the conversation** on the page.

---

Next: **[[Command line|Command-line]] →**
