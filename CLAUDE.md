# midi-gen - Project Context

## Overview
This is a standalone creative MIDI music generation agent that uses the Claude Code SDK to write custom Python code for generating unique MIDI files. For each user request, it creates fresh Python code using the music21 library - no templates or pre-made generators, every piece is created from scratch.

## How It Works
1. User runs `python creative_midi_agent.py`
2. Interactive prompt asks for music description
3. Agent writes custom Python code using music21
4. Code is executed to generate unique MIDI file
5. MIDI file is saved with descriptive name

## Key Features
- **Fresh code every time**: Each generation writes new Python script per request
- **Claude Code SDK integration**: Uses `query()` function for AI interaction
- **No templates**: Every piece is uniquely generated from scratch
- **music21 library**: Full access to professional music theory and MIDI capabilities
- **Smart duration**: Understands context (sound effects are short, songs are 2-3 minutes)

## Usage Examples

### Basic Generation
```bash
python creative_midi_agent.py
# Then enter requests like:
"Create a playful tune for two kittens chasing each other"
"Generate an old-time ragtime piano piece"
"Make a mysterious melody for a haunted house"
```

### Creative Requests
```bash
# Themed music
"Generate music for a robot learning to dance"
"Create a lullaby for a baby dragon"
"Make a victory fanfare for completing a puzzle"

# Mood-based
"Generate something melancholic in a minor key"
"Create an uplifting morning wake-up tune"
"Make spooky Halloween background music"
```

### Technical Requests
```bash
# Specific musical elements
"Generate a piece using only pentatonic scales"
"Create a fugue in the style of Bach"
"Make a 12-bar blues with walking bass"

# Instrument-specific
"Generate a classical guitar etude"
"Create a piano piece with Alberti bass"
"Make a drum solo with complex polyrhythms"
```

## Music Duration Intelligence
The agent automatically determines appropriate duration based on context:
- **General music**: 2-3 minutes (default)
- **Sound effects**: 2-10 seconds
- **Jingles/logos**: 5-15 seconds
- **Classical pieces**: 3-8 minutes
- **Game loops**: 1-2 minutes (designed to repeat)
- **Ringtones**: 20-30 seconds

## Technical Implementation

### Music Theory Features
- **Scales**: Major, Minor (natural/harmonic/melodic), Modes, Pentatonic, Blues, Chromatic, Whole Tone
- **Chords**: Triads, 7ths, 9ths, extended harmony, inversions
- **Progressions**: ii-V-I (jazz), I-V-vi-IV (pop), 12-bar blues, classical cadences
- **Articulations**: Staccato, legato, accent, tenuto
- **Ornaments**: Trills, mordents, turns, grace notes
- **Dynamics**: pp to ff, crescendo, diminuendo, sforzando
- **Expression**: Fermatas, tempo changes, rubato

### Advanced Capabilities
- Voice leading and counterpoint
- Complex rhythms and tuplets
- Key changes and modulation
- Tied notes and slurs
- Multiple instrument parts
- Humanization (velocity and timing variations)
- Proper MIDI velocity settings for audible output

### File Output
```
output/
├── [descriptive_name]_[timestamp].mid  # Generated MIDI files
```

## Configuration

### Agent Settings
- **Model**: claude-sonnet-4-20250514
- **Max Turns**: 10
- **Permission Mode**: acceptEdits (auto-accepts file writes)
- **Allowed Tools**: Write, Bash
- **SDK**: Claude Code Python SDK

### Dependencies
- claude-code-sdk: SDK for Claude integration
- music21: Music theory and MIDI generation
- Python 3.8+

## Best Practices Implemented
1. **Proper stream hierarchy**: Score → Part → Measure
2. **Always use append()** not extend() for streams
3. **Metadata objects** created correctly
4. **makeNotation()** called before saving
5. **Velocity settings** for proper MIDI volume
6. **Error handling** for robust generation

## Common Issues Avoided
- No extend() errors with streams
- Proper metadata.Metadata() object usage
- Correct stream.append() operations
- Appropriate velocities for audible output
- Smart duration based on musical context

## Testing
```bash
# Test basic generation
python creative_midi_agent.py
# Enter: "Create a 10-second victory fanfare"

# Test complex generation
python creative_midi_agent.py
# Enter: "Generate a 2-minute jazz piece with walking bass and piano melody"
```

## Remember
- **Standalone application** - No Claude Code subagent functionality
- **Every generation is unique** - No templates or pre-made code
- **Fresh code each time** - Agent writes new Python script per request
- **Smart defaults** - Understands musical context for duration
- **Professional output** - Uses music21's full capabilities