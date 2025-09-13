# How to Run midi-gen

## Quick Start

1. **Set your API key:**
```bash
export ANTHROPIC_API_KEY="sk-ant-..."  # Get from console.anthropic.com
```

2. **Activate virtual environment:**
```bash
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Run the agent:**
```bash
python creative_midi_agent.py
```

4. **Enter your creative request when prompted:**
```
Your music request: generate a playful tune for two kittens
```

## How It Works

The standalone Python app uses Claude Code SDK to:
1. Accept your music description
2. Write custom Python code using music21
3. Execute the code to generate MIDI
4. Save a uniquely named .mid file

## Example Requests

Try these creative prompts:
- "generate an old time rag piano tune"
- "create a song for two kittens playing"
- "make spooky Halloween music"
- "write a triumphant fanfare"
- "generate underwater ambient music"
- "create a robot learning to dance"
- "make a 5-second doorbell chime"
- "generate a 3-minute classical piece"

## Duration Intelligence

The agent automatically determines appropriate length:
- **Sound effects**: 2-10 seconds
- **Jingles**: 5-15 seconds
- **General music**: 2-3 minutes (default)
- **Classical pieces**: 3-8 minutes
- **Game loops**: 1-2 minutes

## What You Need

**Required:**
- Python 3.8+
- `claude-code-sdk` (installed via pip)
- `music21` (installed via pip)
- Anthropic API key

**Installation:**
```bash
pip install claude-code-sdk music21
```

## Files Created

Each run creates:
- A Python file with the generation code (temporary, can be deleted)
- A MIDI file with a descriptive name (e.g., `playful_kittens_duet_20240312.mid`)

## Troubleshooting

**"ANTHROPIC_API_KEY not set" error:**
```bash
export ANTHROPIC_API_KEY="sk-ant-..."  # Get key from console.anthropic.com
```

**"Module not found" error:**
```bash
pip install claude-code-sdk music21
```

**No MIDI player?**
- Mac: QuickTime can play MIDI files
- Windows: Windows Media Player works
- Any OS: VLC Media Player, MuseScore, GarageBand

**Generation errors:**
- The agent now properly uses `append()` instead of `extend()`
- Metadata is created correctly
- Velocities are set for audible output

## Tips for Best Results

1. **Be specific about mood**: "upbeat", "melancholic", "energetic"
2. **Mention instruments**: "piano", "violin", "full orchestra"
3. **Specify duration if needed**: "30-second ringtone", "5-minute piece"
4. **Include genre**: "jazz", "classical", "electronic"
5. **Describe the scene**: "sunrise over mountains", "busy city street"

## Advanced Usage

Edit `creative_midi_agent.py` to customize:
- Model version (line with `model=`)
- Max conversation turns
- Output directory for MIDI files
- File naming patterns