#  LiveKit Voice Agent

A production-ready voice agent built with LiveKit Agents, featuring real-time speech processing, AI-powered responses, and seamless integration with LiveKit's real-time communication platform.

## Features

- Real-time voice interaction
- AI-powered responses using Mistral AI
- Noise cancellation and audio processing
- Easy integration with LiveKit rooms
- Telnyx phone number integration for PSTN calling
- Customizable system prompts and behavior
- Support for multiple voice models
- Environment-based configuration

##  Prerequisites

- **Python 3.12+** - [Download Python](https://www.python.org/downloads/)
- **UV** (recommended) or pip - [Install UV](https://github.com/astral-sh/uv)
- **LiveKit Server** - [Get LiveKit Cloud](https://livekit.io/cloud) or [Self-host](https://docs.livekit.io/self-hosting/)
- **Mistral AI API Key** - [Get API Key](https://console.mistral.ai/api-keys/)
- **Telnyx Account** - [Sign up for Telnyx](https://telnyx.com/sign-up) (for phone number integration)
- **FFmpeg** - Required for audio processing ([Installation Guide](https://ffmpeg.org/download.html))

## 🚀 Quick Start

### 1. Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/livekit-voice-agent.git
cd livekit-voice-agent

# Create and activate virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: .\venv\Scripts\activate

# Install dependencies with UV (recommended)
uv pip install -e .

# Or with pip
# pip install -e .
```

### 2. Configuration

Copy and configure the environment file:

```bash
cp .env.example .env
```

## 📁 Project Structure

```
livekit-voice-agent/
├── agent.py           # Main agent implementation and entry point
├── prompt.py          # System prompts and conversation templates
├── tool.py            # Custom tools and utilities
├── pyproject.toml     # Project dependencies and configuration
├── .env.example       # Example environment configuration
└── README.md          # This file
```

## 🏃‍♂️ Running the Agent

### Console Mode
Run the agent in console mode:

```bash
# Basic usage
python -m livekit_voice_agent.agent console

# With custom room and identity
python -m livekit_voice_agent.agent console --room my-room --identity assistant

# With debug logging
LOG_LEVEL=DEBUG python -m livekit_voice_agent.agent console
```

### Development Mode
For development with hot-reloading:

```bash
python -m livekit_voice_agent.agent dev
```

Telynx phone number : +17328633049

### Connecting to the Agent

#### Option 1: LiveKit Test App
1. Go to [LiveKit Test App](https://meet.livekit.io/)
2. Enter the room name you started the agent with
3. Start a voice call to interact with the agent

#### Option 2: Custom Client
Use any LiveKit client SDK to connect to the agent's room.

## 🐛 Debugging Common Issues

### No Audio Detected
```
❌ No audio input detected
```
- Verify microphone permissions in your system settings
- Check if the correct audio input device is selected
- Ensure FFmpeg is installed and in your PATH

### Connection Issues
```
❌ Failed to connect to LiveKit server
```
- Verify `LIVEKIT_URL` starts with `wss://`
- Check if API key/secret are correct and have proper permissions
- Ensure your LiveKit server is running and accessible

### Dependency Conflicts
```bash
# Check for conflicts
uv pip check

# Resolve conflicts
uv pip install --upgrade-strategy=only-if-needed -e .
```

### Logs
For more detailed information, check the logs with:
```bash
LOG_LEVEL=DEBUG python -m livekit_voice_agent.agent
```

### File-based Configuration

#### `agent.py`
- Voice model and audio processing settings
- Timeout and retry configurations
- Connection parameters

#### `prompt.py`
- System prompts and conversation templates
- Agent personality and behavior
- Response formatting rules

#### `tool.py`
- Custom tools and utilities
- API integrations
- Data processing functions

## 📁 Project Structure

```
livekit-voice-agent/
├── agent.py           # Main agent implementation
├── prompt.py          # System prompts and templates
├── tool.py            # Custom tools and utilities
├── pyproject.toml     # Project configuration
├── .env.example       # Example environment file
└── README.md          # This file
```

## Development

## 📦 Dependencies

### Core Dependencies
- `livekit-agents`: Core framework for building LiveKit agents
- `livekit-plugins-noise-cancellation`: Real-time noise cancellation
- `python-dotenv`: Environment variable management
- `pydantic`: Data validation and settings management
- `loguru`: Modern logging utility

### Development Dependencies
- `black`: Code formatting
- `mypy`: Static type checking
- `pytest`: Testing framework
- `pytest-asyncio`: Async test support

### Adding New Features

1. **Add new tools**:
   - Create a new function in `tool.py`
   - Register it with the `@tool()` decorator
   - Update the system prompt to inform the agent about the new tool

2. **Modify behavior**:
   - Adjust the system prompt in `prompt.py`
   - Modify the agent's logic in `agent.py`

## 🐛 Troubleshooting

### Common Issues

#### Connection Problems
```
❌ Failed to connect to LiveKit server
```
- Verify `LIVEKIT_URL` starts with `wss://`
- Check API key/secret permissions
- Ensure your LiveKit server is running and accessible

#### Audio Issues
```
❌ No audio detected
```
- Check microphone permissions
- Verify audio input/output devices
- Ensure FFmpeg is installed and in PATH

#### Dependency Conflicts
```bash
# Check for conflicts
uv pip check

# Resolve conflicts
uv pip install --upgrade-strategy=only-if-needed -e .
```

### Getting Help
- Check the [LiveKit Documentation](https://docs.livekit.io/)
- Search [LiveKit Community](https://github.com/livekit/livek


by ~chaitanya ♥️
