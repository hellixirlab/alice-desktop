<p align="center">
  <a href="https://apps.microsoft.com/detail/9n9ndf0hj9q3"><strong>Get Alice free on the Microsoft Store</strong></a> &nbsp; · &nbsp;
  <a href="https://hellixir.com/en/lab/alice-desktop-for-windows">Getting started</a> &nbsp; · &nbsp;
  <a href="README.md">Türkçe</a>
</p>

<a href="https://apps.microsoft.com/detail/9n9ndf0hj9q3">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/open-en.webp">
    <img width="1040" src="images/notch-en.webp" alt="Alice Desktop for Windows. A pair of eyes at the top edge expands into a notch with a clock on hover. A click reveals the last chat and an upcoming reminder.">
  </picture>
</a>

# Meet Alice Desktop

**Alice Desktop is an AI assistant that lives in a small notch at the top of your Windows screen.** At rest, all you see is a pair of eyes. Move your pointer over them and the notch widens. Click to open Alice, ask a question, return to a conversation or check what’s coming up.

I call the notch the **Island**. In the demo above, I’ve asked how to get rid of the hiss in a recording. I’ve also set a reminder to test the microphone again at 6:30 pm. A few hours and a dozen windows later, I can still find both in one place.

## Try it in two minutes

1. [Install Alice](https://apps.microsoft.com/detail/9n9ndf0hj9q3) and choose **Later** in the welcome guide. This first experiment works without an AI account.
2. Click the gear in the Island. Open **Settings → Tasks** and type `Remind me to take a break in 2 minutes`.
3. Click **Preview the plan**, check the time and click **Schedule**. Leave Alice running. In two minutes, look at the top of your screen.

![Another reminder unfolds from the notch. Alice asks me to test the mic again and check the first syllable.](images/notify-en.webp)

**Remember where you left off.** Say you notice that the first syllable is missing from a recording. Add that detail to your note in **Memory**. Even if you edit the note after setting a reminder with **Follow up**, Alice shows you the latest version. Missed it? Check **While you were away**.

**Waiting for a file?** Set up a folder watch. Alice checks a folder on your computer at the interval you choose and lets you know what changed.

## Ask about what’s on your screen

You try to open an audio file and get a long error message. In **Chat**, click the frame icon beside the paperclip, draw a box around the message and ask, “What does this error mean? What should I check first?”

![Alice in the Sakura look, with a selected screen region and a question ready to send to ChatGPT in the open notch.](images/ask-en.webp)

Check the image for private details before sending it. The model you choose receives your question and the attachment. You can also attach a file, such as your microphone manual, and ask which page explains how to adjust input levels.

## Pick a look for Alice

[![Five of the looks available in Alice Desktop. Sakura, Obsidyen, Buz IV, Güneş and Ametist.](images/looks.webp)](images/appearance.webp)

Choose from **15 looks** or let Alice wear a different one each day. Open the notch and drag the 3D character out onto your desktop. When the notch is closed, you can have it show the time or date in place of the eyes.

[See the full Windows desktop with the closed notch and appearance gallery](images/appearance.webp)

## Which AI can I use?

| Your setup | How to get started |
| --- | --- |
| **ChatGPT or Claude** | The guide helps you find Codex CLI for ChatGPT or Claude Code for Claude and sign in with your account. |
| **Gemini** | Connect through **Settings → Providers**. |
| **Models on your PC** | Connect a supported model you run in Ollama or LM Studio. |
| **No AI account** | Start with reminders, folder watches and your own notes. |

Alice is free to download. Available features depend on your model and tools. Your provider’s fees and usage limits apply. Requests made with an API key may be billed separately.

## Keep an eye on your code

Your app keeps forgetting the dark theme you chose. In **Code**, pick your project folder and ask Claude Code or Codex to track down the cause. Switch to another window and follow progress in the notch.

![Alice in the Obsidyen look, with Claude Code and a sample project folder selected. The message asks why dark mode resets and leaves the files unchanged.](images/dev-en.webp)

For a larger job, open **Team** and start with a request like this.

> Add light and dark themes to the preferences screen. Remember my choice when I quit and reopen the app. Write a test to check that it sticks.

Review the plan, choose a model for each role and set a limit on agent turns. Click **Start** to put the team to work. If you choose to save progress locally for 30 days, Alice shows you what changed when you come back.

<details>
<summary><strong>See a sample plan, the resume check and the project report</strong></summary>

| Review the plan | Check the changes | Inspect the result |
| --- | --- | --- |
| [![Assignments and model choices](images/plan.png)](images/plan.png) | [![A changed file flagged for review](images/resume.png)](images/resume.png) | [![Test results and project report](images/report.png)](images/report.png) |

Click a screenshot to enlarge it. These boards show a test project in the Turkish interface. Generating a plan can count against your usage allowance. Coding tools can read and modify project files within their permissions. Only run tests in projects you trust.

</details>

## Frequently asked questions

**Will it run on my PC?**

The Microsoft Store beta runs on x64 PCs with Windows 10 version 2004 (build 19041) or later, including Windows 11 x64. You don’t need a physical screen cutout.

**What if the notch covers a browser tab?**

With a window underneath, the closed or compact Island fades as your pointer reaches it. Click right away to reach the tab. Let the pointer rest there for a moment and Alice comes back.

**Where does my data go?**

Reminders and folder watches run on your computer. In Chat, messages, attachments and relevant memory notes may go to your chosen service. [Read the privacy policy.](https://hellixir.com/alice/gizlilik)

**Where do I get updates?**

Install and update Alice through the [Microsoft Store](https://apps.microsoft.com/detail/9n9ndf0hj9q3). This repository hosts a product overview and screenshots. The app’s source code is private. Before uninstalling, disconnect any linked coding tools in **Settings → Agents**.

## What happens when I leave my desk?

Imagine walking over to your Alice robot at home that evening and asking, “Alice, why were we going to test the mic again?” What if one note you chose to share from your PC was enough for her to say, “We were losing the first syllable”?

That’s what I’d like to explore with **AliceOS**. Continuing across devices is still a future project.

---

[**Get Alice from the Microsoft Store**](https://apps.microsoft.com/detail/9n9ndf0hj9q3) &nbsp; · &nbsp; [Read the full story on Hellixir Lab](https://hellixir.com/en/lab/alice-desktop-for-windows) &nbsp; · &nbsp; [Feedback](https://hellixir.com/en/lab/contact)

<sub>Mustafa Yalçın · Hellixir. The notch demos show Alice’s interface with sample data inside a simulated display. The full desktop screenshot comes from the Windows beta. The Team boards show a test project.</sub>
