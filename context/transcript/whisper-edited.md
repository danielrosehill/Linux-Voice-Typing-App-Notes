# Linux Voice Typing Application - Development Notes

## Project Overview and Motivation

The purpose of this repository is to gather notes regarding speech-to-text on Linux. This has been a focus area for about a year now, and developing this application is one of the most important side projects I want to complete. It addresses a personal need and would be tremendously beneficial.

### The Value of Context Documentation

Working with AI tools daily has taught me that more context is always better - you can remove irrelevant details, but starting with comprehensive context is crucial. When you describe what you've tried, what hasn't worked, and what you're aiming to do, you can gradually filter this into a development specification. This "spec-led development" approach produces superior results because the agent understands exactly what's been attempted and what's needed.

## Speech-to-Text Technology

### Current Tools and Approaches

Whisper has proven to be very, very good for speech-to-text. I'm currently working on creating a fine-tuned version of Whisper - this has been a backburner project for about a year. I gathered training data last week but ran into challenges with the fine-tuning process. However, the application development is the higher priority.

The connection between these efforts is that if I eventually succeed with the fine-tune, it would be valuable to use that for either local or cloud inference.

### Cloud vs. Local Processing Philosophy

My overall philosophy for speech-to-text is that I prefer cloud processing. While I've used local STT and appreciate the cost savings and data privacy, my AMD GPU hasn't delivered the same performance as cloud solutions. The cost of cloud-based speech-to-text transcription is actually very reasonable for its utility - especially the mini models for transcription. I'd rather invest time in getting a working solution than focusing on cost avoidance.

## Application Requirements

### Operating System Level Integration

The goal is to create a tool that does text entry at the operating system level. Since I use Wayland, I've identified ydotool as the go-to virtual keyboard. While Wayland has security considerations around virtual keyboards, OS-level integration is essential and represents the gold standard.

Application-level solutions have significant limitations:
- A Chrome extension works in the browser but not in IDEs
- VS Code extensions work in main entry but not in sidebars
- Building up personal dictionaries and corrections shouldn't require multiple subscriptions across different applications

Having one unified system-level solution avoids replication and provides consistency.

### Target User Experience: Near-Synchronous Typing

What I want primarily is near-synchronous typing, but not necessarily real-time. Real-time transcription where words appear immediately as you speak can be jarring. I actually prefer a slight lag - perhaps 15-30 seconds.

A 15-second lag has several advantages:
- Less jarring than immediate real-time typing
- Allows for meaningful post-processing
- Provides manageable chunks for processing
- Lets you stay oriented in the text you're dictating

## Post-Processing Architecture

### Two-Stage Processing Approach

Post-processing involves two discrete, valuable processes:

#### 1. Personal Dictionary Replacement

Personal dictionary replacement handles unique terms that STT models consistently misrecognize. For example, my surname "Rosehill" is uncommon and almost always gets transcribed incorrectly without correction. Once added to the personal dictionary, substitutions happen automatically.

#### 2. Text Cleanup

Text cleanup has evolved significantly. Initially, I used a two-stage process:
1. Whisper for transcription
2. Send to an LLM (like Gemini or GPT-3.5) for formatting

The system prompt was essentially: "This is scrappy spoken text - add punctuation, paragraph spacing, and make it more readable." This worked really well with fairly cheap models since it was straightforward text processing.

The transcribe-and-optimize workflow had two buttons:
- "Transcribe" - STT only
- "Transcribe and Optimize" - Both stages

### Modern Approach: Single-Process with Multimodal Models

Gemini's multimodal audio support is exciting because it enables a single-workflow approach. We can send audio with a system prompt: "You're receiving audio recorded by a user. You'll find errors, ums, and pause words. Transcribe it but also make it better."

This single-process approach has advantages:
- Simpler architecture
- One API call instead of multiple stages
- Everything completes in one operation
- Text goes directly to clipboard

The main consideration is API cost - I need to evaluate whether Gemini is significantly more expensive than Whisper, which is reliably affordable.

### Arguments for Multi-Stage Processing

There's a valid argument for keeping tasks separated:
- Breaking into chunks (STT, then cleanup) provides more flexibility
- Easier to modify cleanup logic independently
- More control over each stage

This is largely an architectural decision rather than a functional limitation.

## Use Cases

### Primary Applications

Voice typing is used extensively for:
- **AI projects and workflows** - The original use case. Voice typing is highly efficient for writing long information quickly and getting context into AI workflows
- **Blog writing** - Creating blog outlines and drafts
- **Email composition** - Dictating emails conversationally
- **Prompt-based writing** - Saying "I'd like to write an email to these people and convey the following..." rather than typing directly

### Initial Implementation Focus

For the initial implementation, prioritize:
- Voice typing with keyboard entry
- Lightweight transcript cleanup
- 15-second lag (probably optimal for UI feel and chunking)
- Cloud inference speed testing

## Local Implementation Considerations

### Model Selection

For local implementation using Whisper models:
- **Base** - Had good quality-over-time profile in benchmarks
- **Large** - Required for acceptable quality in recent testing
- **Turbo** - Tested but required going up to Large for usable results

For my AMD GPU setup, Large would probably be the target for local implementation.

### Hardware Constraints

My system has an AMD GPU with ROCm, which makes local AI implementation trickier than NVIDIA setups. This was a budget decision made before getting into AI work.

## User Interface Design

### Input Control

The preferred input method uses **F13** (not on most keyboards, mapped to a physical button):
- **Tap to start** recording
- **Tap to stop** recording
- **Audio feedback** - Different beep tones for start (chirpy) and stop (boom)

This is simpler and cleaner than:
- Voice Activity Detection (VAD) - Don't like always-on microphone
- Wake words - Not suitable for this use case
- Complex control interfaces

### Application Window Behavior

The GUI should:
- Compact into the system tray by default
- Remain accessible from system tray
- Exit permanently only from system tray menu
- Not require user choice about windowing behavior - make executive decisions

Don't show unnecessary options. Make decisions and implement them.

### Persistent Storage

Store the following securely in local storage:
- **API key** (OpenAI or other provider)
- **Last microphone selection** - Default to previously used mic if available
- **Personal dictionary**
- **User preferences**

### Microphone Management

Critical features for microphone handling:

**Selection and Persistence**
- Remember last microphone choice
- Default to previous mic if available
- Don't waste time selecting if multiple mics are available

**Level Testing Tool**
- Keep as extra feature: View > Check Level
- Show decibel meter for quick diagnosis
- Identify clipping or insufficient signal
- Not always visible (can be distracting)

**Smart Feedback**
- Display messages: "Your mic levels are great" or "You're clipping"
- Suggest actions: "Reduce microphone volume 20%"
- Help diagnose audio issues quickly

### Advanced Features (Not First Implementation)

Features to consider for future versions:
- **VAD (Voice Activity Detection)** - Don't find it necessary; prefer manual control
- **Background noise removal** - Works well out of the box; tools like Deepnet are effective
- **Wake words** - Not preferred; hardware button is cleaner

## Language and Localization

Initially focus on **English only** for the prototype. I occasionally write emails in Hebrew (a few times daily), but implement other languages only after the English version works well.

## Personal Dictionary Management

### Importance and Use Cases

The personal dictionary is critical for:
- **Technical terminology** - Docker, GitHub, Hugging Face, etc.
- **Names and unique terms** - Proper nouns, company names
- **Domain-specific vocabulary** - Terms used frequently in specific contexts

Building up this dictionary over time makes a significant difference in transcription quality.

### Export and Version Control

Important features:
- **Export capability** - Save dictionary to file
- **Cross-environment replication** - Use same dictionary across systems
- **Version control** - Consider storing in GitHub
- **Incremental improvement** - Build over time through regular use

## Performance Considerations and Priorities

### Cautionary Notes on Feature Addition

Be wary of adding too many processing elements simultaneously:
- VAD
- Background noise removal
- Personal dictionary application
- Punctuation and formatting

Each element adds processing overhead, especially for local models. The collective demand can be significant.

### Highest Priority Features

The most impactful improvements beyond basic transcription accuracy:

1. **Punctuation** - Critical for readability
2. **Paragraph spacing** - Creates structure and flow

With these two features plus the basic text remediation prompt ("add paragraphs"), you can produce email-ready text with minimal manual fixes.

## Future Integration: Fine-Tuned Model

Down the road, the ideal scenario would be:
- Deploy a custom Whisper fine-tune
- Make it locally available
- Integrate it into this tool

This would be amazing and very cool. However, the current focus is on stock Whisper models since the fine-tune isn't ready yet.

## The Complete STT Stack

### Multiple Components Working Together

Speech-to-text excellence isn't about one component - it's about getting multiple elements right:

1. **Clear speech** - Speaking manner and articulation matter
2. **Microphone selection** - Different mics for different situations (studio vs. remote/street)
3. **Pre-processing** - Real-time audio stream optimization (background noise removal, signal processing)
4. **The model** - STT engine (Whisper, etc.)
5. **Post-processing** - Transcript cleanup and formatting

### The Reality of STT Quality

The best results occur when attention is given to each individual component. It's not about having the most cutting-edge model with unparalleled accuracy - it's about the entire chain or stack working together effectively.

Each component contributes to the overall quality, and the system is only as strong as its weakest link.

## Development Timeline and Sharing

The goal is to reach a viable prototype for personal use very soon. If it proves good enough to be useful to others, I'll share it openly.

This documentation was fittingly transcribed using voice typing since the repository is about voice typing tools.