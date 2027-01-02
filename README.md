# Awesome AI Audiobook Tools [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of AI narration, retailer auto-narration programs, open-source ebook-to-audiobook converters, and production tools for indie authors turning a book into an audiobook.

Indie authors now have three routes to an audiobook: a retailer's own digital narration program (free, but tied to that store), an AI narration studio or open-source pipeline (you own the files, but each store sets its own rules), or a human narrator (most expensive, accepted everywhere). This list covers all three, plus the tools to prepare a clean manuscript, edit and master audio, and package chapters. Store rules on AI narration differ and change often. ACX, for example, requires human narration unless Audible authorizes otherwise, while Spotify and Google Play accept disclosed digital narration. Always check the linked rules before you upload.

⭐ = recommended pick.

## Contents

- [Manuscript and Narration-Ready Text](#manuscript-and-narration-ready-text)
- [Retailer Digital Narration Programs](#retailer-digital-narration-programs)
- [AI Narration Studios](#ai-narration-studios)
- [Open-Source Ebook to Audiobook Converters](#open-source-ebook-to-audiobook-converters)
- [Open-Source Text-to-Speech Engines](#open-source-text-to-speech-engines)
- [Human Narration and Distribution](#human-narration-and-distribution)
- [Recording, Editing, and Mastering](#recording-editing-and-mastering)
- [Packaging, Tagging, and Listening](#packaging-tagging-and-listening)
- [Rules and Guides](#rules-and-guides)

## Manuscript and Narration-Ready Text

Every narration tool works better from a clean, chapter-structured EPUB or document: real text headings, no text in images, and footnotes that will not be read aloud by accident.

- ⭐ [ImagineYourBook](https://www.imagineyourbook.com/) - AI book writer that drafts a complete book from your idea or outline, lets you edit it by instruction, and exports EPUB and Word. The EPUB is the input format for several narration routes below (Spotify Audiobook Creation Tools, ElevenLabs Studio). It does not narrate audio itself, and drafts need author review. $0 7-day trial (card required), then $24.99/month.
- [calibre](https://calibre-ebook.com/) - Free ebook manager with an EPUB editor and converter, handy for fixing headings and the table of contents before narration.
- [Pandoc](https://pandoc.org/) - Free command-line converter from Markdown, DOCX, and many other formats to EPUB.

## Retailer Digital Narration Programs

Free or low-cost programs where the store narrates your ebook with its own synthetic voices. Each one has eligibility rules, and most keep the audiobook inside that store.

- ⭐ [Google Play Books auto-narrated audiobooks](https://play.google.com/books/publish/autonarrated/) - Converts ebooks into audiobooks with 50+ narrator voices in English, Spanish, French, German, Hindi, and Brazilian Portuguese, with a pronunciation editor. The audio file can be downloaded for other platforms.
- [Apple Books digital narration](https://authors.apple.com/support/4973-get-started-digital-narration) - Free digital narration for English ebooks already on Apple Books, requested through a preferred partner (such as Draft2Digital). Titles appear as "Narrated by Apple Books".
- [Kindle Virtual Voice](https://kdp.amazon.com/en_US/help/topic/GFAQU3LUEHCRB8KD) - KDP beta (invite only, US marketplace) that turns an eligible live, reflowable Kindle ebook into an Audible audiobook with a virtual voice. Requires an NCX or Kindle interactive table of contents.
- [Spotify Audiobook Creation Tools](https://support.spotify.com/us/authors/article/audiobook-creation-tools/) - Upload an EPUB in Spotify for Authors and publish it to Spotify with an ElevenLabs digital voice (English and Spanish, eligible markets, limited projects per account).

## AI Narration Studios

Generate the audio yourself and keep the files. Check each store's AI narration rules before distributing.

- ⭐ [ElevenLabs Studio](https://elevenlabs.io/audiobooks) - Long-form AI narration editor that imports EPUB, PDF, DOCX, or text, supports multiple voices per book and pronunciation control, and can export for Spotify.
- [Descript](https://www.descript.com/) - Edit audio by editing the transcript, with AI voices for fixing lines in a recorded narration.
- [Fish Audio MCP](https://github.com/AceDataCloud/FishMCP) - Metered text-to-speech for generating narration from prepared chapter segments and retrieving audio by task ID.
- [MartLLM](https://martllm.com/docs/media) - Text-to-speech API and MCP server with ElevenLabs, Gemini, MiniMax, Qwen and other voice models under one prepaid key, billed per 1,000 characters, with a free price quote before each request.
- [Murf](https://murf.ai/) - AI voice generator and text-to-speech studio with many voices and languages.
- [Narration Box](https://narrationbox.com/) - AI voice studio with an audiobook creator, voice cloning, and free tools such as an ACX compliance checker.
- [Speechify Studio](https://speechify.com/studio/) - AI voice studio for voiceovers and long-form narration.
- [WellSaid](https://www.wellsaid.io/) - Voiceover production platform with licensed AI voices, aimed at teams.

## Open-Source Ebook to Audiobook Converters

Run narration locally from an EPUB, usually with chapter markers in the output.

- ⭐ [ebook2audiobook](https://github.com/DrewThomasson/ebook2audiobook) - Converts ebooks to audiobooks with chapters and metadata, many TTS engines, voice cloning, and a web UI.
- [abogen](https://github.com/denizsafak/abogen) - Generates audiobooks from EPUB, PDF, and text with synchronized subtitles, built on Kokoro.
- [audiblez](https://github.com/santinic/audiblez) - Command-line and GUI tool that turns an EPUB into an M4B audiobook with Kokoro voices.
- [epub2tts](https://github.com/aedocw/epub2tts) - Turns an EPUB or text file into an M4B audiobook with chapters, using several TTS engines.
- [epub_to_audiobook](https://github.com/p0n1/epub_to_audiobook) - EPUB to audiobook converter with a web UI, optimized for Audiobookshelf.

## Open-Source Text-to-Speech Engines

Models and engines the converters above build on, for authors comfortable with Python or Docker.

- ⭐ [Kokoro](https://github.com/hexgrad/kokoro) - Small, fast open-weight TTS model (82M parameters) popular for local audiobook narration.
- [Chatterbox](https://github.com/resemble-ai/chatterbox) - Open-source TTS models from Resemble AI with zero-shot voice cloning and multilingual support.
- [Coqui TTS](https://github.com/idiap/coqui-ai-TTS) - Maintained fork of the Coqui deep learning TTS toolkit, including XTTS voice cloning.
- [F5-TTS](https://github.com/SWivid/F5-TTS) - Open-source flow-matching TTS model with zero-shot voice cloning.
- [Kokoro-FastAPI](https://github.com/remsky/Kokoro-FastAPI) - Dockerized, OpenAI-compatible API server for Kokoro, useful for batch narration.
- [Piper](https://github.com/OHF-Voice/piper1-gpl) - Fast local neural TTS engine with many downloadable voices, a command line, and a Python API.

## Human Narration and Distribution

Hire or cast a narrator, then distribute the finished audiobook to stores and libraries.

- ⭐ [ACX](https://www.acx.com/) - Amazon's marketplace to find narrators and distribute audiobooks to Audible, Amazon, and Apple. Requires human narration unless Audible authorizes otherwise.
- [Author's Republic](https://www.authorsrepublic.com/) - Audiobook production and wide distribution to retail, library, and streaming channels.
- [Draft2Digital](https://www.draft2digital.com/) - Ebook distributor and Apple's preferred partner for indie authors requesting Apple Books digital narration.
- [Spotify for Authors](https://authors.spotify.com/) - Audiobook distribution to Spotify and other retailers (formerly Findaway Voices). Accepts disclosed digital voice narration.
- [Voice123](https://www.voice123.com/) - Voice actor marketplace for casting a human narrator.

## Recording, Editing, and Mastering

For narrating your own book or polishing AI output to store specs.

- ⭐ [Audacity](https://www.audacityteam.org/) - Free, open-source audio editor for recording, editing, and mastering narration.
- [Adobe Podcast Enhance](https://podcast.adobe.com/enhance) - Browser tool that cleans up voice recordings made in a less than ideal room.
- [Auphonic](https://auphonic.com/) - Automatic leveling, noise reduction, and loudness normalization for spoken audio.
- [Hindenburg](https://www.hindenburg.com/) - Audio editor built for spoken-word storytelling, podcasts, and audiobooks.
- [iZotope RX](https://www.izotope.com/en/products/rx.html) - Professional audio repair suite for noise, clicks, and mouth sounds.
- [REAPER](https://www.reaper.fm/) - Affordable digital audio workstation widely used by audiobook narrators.
- [SpokesX Audio Loudness & LUFS Calculator](https://www.spokesx.com/tools/video-audio-loudness-lufs-calculator) - Free browser calculator for spoken-word loudness (LUFS), true-peak headroom, voice-over-background separation, and two-pass FFmpeg loudnorm commands with no file upload.

## Packaging, Tagging, and Listening

Turn chapter files into a single audiobook, fix metadata, and listen to the result like a reader would.

- ⭐ [m4b-tool](https://github.com/sandreas/m4b-tool) - Command-line tool to merge, split, and chapterize audiobook files into M4B.
- [Audiobook Builder](https://www.splasm.com/audiobookbuilder/) - Mac app that joins audio files into chaptered audiobooks for Apple devices.
- [Audiobookshelf](https://github.com/advplyr/audiobookshelf) - Self-hosted audiobook server and apps, useful for proof-listening on your phone.
- [tone](https://github.com/sandreas/tone) - Single-binary audio tagger and metadata editor for M4B, MP3, and more.

## Rules and Guides

- [ACX Audio Submission Requirements](https://www.acx.com/help/audio-submission-requirements/201456300) - Technical specs (loudness, noise floor, file format) and the human narration rule for ACX.
- [Apple Books Digital Narration](https://authors.apple.com/support/4519-digital-narration-audiobooks) - Apple's overview of its free digital narration program for indie authors.
- [Kindle Virtual Voice Eligibility](https://kdp.amazon.com/en_US/help/topic/GJSXT4GZLP4PL62B) - KDP's criteria (live, reflowable, NCX table of contents, supported language, no existing Audible audiobook).
- [Spotify Digital Voice Narration](https://support.spotify.com/us/authors/article/digital-voice-narration/) - Spotify's policy and disclosure for digitally narrated audiobooks.
- [How To Make An Audiobook](https://kindlepreneur.com/how-to-make-an-audiobook/) - Kindlepreneur guide to producing and publishing an audiobook as an indie author.

## Related Lists

- [Awesome Lists for Writers and Self-Publishers](https://github.com/grades2018/awesome-lists-for-writers) - Hub of curated lists for writing, editing, publishing, and marketing books.
- [Awesome KDP AI Tools](https://github.com/grades2018/awesome-kdp-ai-tools) - AI writing, editing, formatting, and cover tools for Amazon KDP authors.
- [Awesome Book Trailer Tools](https://github.com/grades2018/awesome-book-trailer-tools) - Tools for book trailers, BookTok clips, and short promo videos.
- [Awesome Markdown to Book](https://github.com/grades2018/awesome-markdown-to-book) - Turning Markdown into EPUB, print-ready PDF, and websites.

## Contributing

PRs welcome, see [CONTRIBUTING.md](CONTRIBUTING.md). Keep entries relevant to turning a book into an audiobook, with official links and one-line blurbs.

If this list is useful to you, a star helps other authors find it.

This list is curated by the ImagineYourBook team; other tools are included on merit.
