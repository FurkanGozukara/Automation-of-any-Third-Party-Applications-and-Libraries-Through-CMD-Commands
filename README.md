<!-- SECOURSES:START -->
<div align="center">

# Automate CMD Commands in C#: Batch Runner with WPF and Whisper

**A small .NET 6 WPF app that runs any command-line tool on a whole folder, two processes at a time, shown with OpenAI Whisper translating videos into English subtitles.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=dP53wzLwqMA"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **Course materials by Dr. Furkan Gözükara.** The lectures are free to watch. More files, apps and direct support are on Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Questions about using the materials? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).

Many good tools only have a command line and handle one file per call. This C# project shows how to put a window in front of such a tool, pick a file or a folder, and start the command for every file without freezing the interface.

Dr. Furkan Gözükara writes the whole program in the video, from an empty project to the GitHub upload. OpenAI Whisper is the example, and the same pattern works for ImageMagick, FFmpeg or any other program you can start from CMD.

## What you get

- Folder and file picker, language list and Whisper model list
- `Parallel.ForEach` with a limit of two processes at once
- Each command is written to its own `.cmd` file and started with `ProcessStartInfo`
- The batch runs in a task, so the window stays responsive
- `Interlocked` counter for safe file names across threads
- An extension method that turns enum values into names such as `medium.en`

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=dP53wzLwqMA"><img src="https://img.youtube.com/vi/dP53wzLwqMA/maxresdefault.jpg" width="100%" alt="Run Several CMD Processes at Once From C#: Parallel.ForEach and a Responsive WPF UI (2022)"></a><br><a href="https://www.youtube.com/watch?v=dP53wzLwqMA"><b>Run Several CMD Processes at Once From C#: Parallel.ForEach and a Responsive WPF UI (2022)</b></a><br><a href="https://furkangozukara.com/videos/run-several-cmd-processes-at-once-from-c-parallel-foreach-and-a/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=msj3wuYf3d8"><img src="https://img.youtube.com/vi/msj3wuYf3d8/maxresdefault.jpg" width="100%" alt="Free AI Subtitles for Any Video: OpenAI Whisper Speech to Text on Windows (2022 Guide)"></a><br><a href="https://www.youtube.com/watch?v=msj3wuYf3d8"><b>Free AI Subtitles for Any Video: OpenAI Whisper Speech to Text on Windows (2022 Guide)</b></a><br><a href="https://furkangozukara.com/videos/how-to-do-free-speech-to-text-transcription-better-than-google/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=_nKwisL8dTs"><img src="https://img.youtube.com/vi/_nKwisL8dTs/maxresdefault.jpg" width="100%" alt="How to Code a C# .NET Software to Batch Convert Images (e.g. PNG) into WEBP to Save 33% - Lossless"></a><br><a href="https://www.youtube.com/watch?v=_nKwisL8dTs"><b>How to Code a C# .NET Software to Batch Convert Images (e.g. PNG) into WEBP to Save 33% - Lossless</b></a><br><a href="https://furkangozukara.com/videos/how-to-code-a-c-net-software-to-batch-convert-images-e-g-png-into/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=I4cnX_odC1M"><img src="https://img.youtube.com/vi/I4cnX_odC1M/maxresdefault.jpg" width="100%" alt="From Frozen UI to Fully Responsive: C# Async, Await and Task in a .NET 7 WPF App (2022)"></a><br><a href="https://www.youtube.com/watch?v=I4cnX_odC1M"><b>From Frozen UI to Fully Responsive: C# Async, Await and Task in a .NET 7 WPF App (2022)</b></a><br><a href="https://furkangozukara.com/videos/from-frozen-ui-to-fully-responsive-c-async-await-and-task-in-a-net-7/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 🗂️ Files to read

| File | Purpose |
|---|---|
| [MainWindow.xaml.cs](MainWindow.xaml.cs) | All the logic: options, folder loop, parallel limit, starting the command |
| [MainWindow.xaml](MainWindow.xaml) | The window |
| [PublicExtensions.cs](PublicExtensions.cs) | Converts the model enum into the name that Whisper expects |
| [Project file](Automation%20of%20Applications%20Through%20CMD.csproj) | Targets .NET 6 and enables Windows Forms for the folder dialog |

## ▶️ Run it

1. Install the command-line tool you want to automate and check that it starts from a CMD window. For Whisper, `whisper --help` must work.
2. Open [the solution](Automation%20of%20Applications%20Through%20CMD.sln) in Visual Studio 2022 and press F5.
3. Pick a folder or a file, choose the language and the model, and start the batch.

To use another tool, change this one line in `startCmd`:

```csharp
string srCommand = @$"cmd /K whisper ""{vrFilePath}"" --language {srSelectedLanguage} --model {srSelectedModel} --device cuda --task translate";
```

`--task translate` writes English text. Use `--task transcribe` to keep the spoken language, and `--device cpu` if you have no NVIDIA GPU.

**Full guide with chapters and transcript:** [Run Several CMD Processes at Once From C#](https://furkangozukara.com/videos/run-several-cmd-processes-at-once-from-c-parallel-foreach-and-a/)

## 📖 Guides on furkangozukara.com

- [C# .NET Based Business Applications Coding Videos](https://furkangozukara.com/playlists/c-net-based-business-applications-coding-videos/): Real-world C# .NET coding videos: build business and utility applications, batch image converters, multiplayer game servers.
- [C# .NET Core Programming: Tips - Guides - Best Practices - Tutorials](https://furkangozukara.com/playlists/c-net-core-programming-tips-guides-best-practices-tutorials/): Welcome to our C# .NET Core Programming playlist!
- [C# Tutorial: Full Course For Beginners 👨‍💻 (FREE) - In English 2022](https://furkangozukara.com/playlists/c-tutorial-full-course-for-beginners-free-in-english-2022/): Programming is the process of creating computer programs that allow users to interact with a computer system to perform specific tasks.
- [C# Programming (Advanced/Intermediate) Full Course 👨‍💻 (FREE)](https://furkangozukara.com/playlists/c-programming-advanced-intermediate-full-course-free/): A Comprehensive Guide to .NET Programming, Database Design.

## 🧩 Related SECourses apps and posts

- **[Whisper-WebUI Premium: Fast Speech to Text Transcription App, 1-Click](https://www.patreon.com/posts/145395299)**: Whisper-WebUI Premium turns video or audio into subtitles in 100 languages; its INT8 engine transcribed a 1 hour 29 minute lecture in 32 seconds. ([guide](https://furkangozukara.com/apps/whisper-webui-premium-fast-speech-to-text-transcription-app-1-click/))
- **[C# Async Await Synchronization: Multithreaded Programming in .NET Core](https://www.patreon.com/posts/77858916)**: C# source code that shows how to achieve synchronization in async await multithreaded programming on .NET Core, with an example project using SemaphoreSlim. ([guide](https://furkangozukara.com/apps/c-async-await-synchronization-multithreaded-programming-in-net-core/))

## ❓ Questions and answers

**How do I run several CMD processes at once in C#?**

Call a method that starts the process and waits for its exit inside `Parallel.ForEach`, and set `MaxDegreeOfParallelism` to the number of processes you want.

**How do I keep a WPF window responsive while commands run?**

Read the values from the controls first, then start the batch with `Task.Factory.StartNew`. Background threads cannot read the controls directly.

**What is the difference between cmd /C and cmd /K?**

`/C` closes the command window when the command is finished. `/K`, used here, keeps it open so you can read the output.

**Is there a ready app for subtitles instead of code?**

Yes. [Whisper-WebUI Premium](https://www.patreon.com/posts/145395299) is the SECourses app for transcription and translation, with a one-click installer.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

<!-- SECOURSES:END -->
