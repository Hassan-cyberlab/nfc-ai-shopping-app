# NFC-AI Shopping Assistant

An Android app built for a university accessibility project: it lets visually impaired and low-vision users read product information by scanning an NFC tag, then hear it read aloud, with AI-generated recommendations layered on top.

## How it works

- **Scan** a product's NFC tag to pull its details from a local Room database.
- **Listen**: product info and recommendations are read aloud with text-to-speech (Edge TTS, with a local fallback).
- **AI recommendations**: a Groq-backed client suggests related products based on scan history.
- **History**: past scans are stored locally and browsable in-app.

## Architecture

- Java, MVVM (`model/`, `ui/`, `data/`)
- Room database (`data/database`, `data/dao`, `data/entity`) with a pre-populated product catalog
- Repository layer (`data/repository`) separating data access from the UI
- `network/` package: `GroqClient` (AI recommendations), `EdgeTtsClient` (text-to-speech), with local caching and fallback handling

## Status

A team project built for accessibility coursework, not an actively maintained production app.
