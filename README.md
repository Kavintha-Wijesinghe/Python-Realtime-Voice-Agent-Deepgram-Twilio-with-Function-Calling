# AI Phone Agent — Customer Support & Order Automation

**Real-time conversational AI with Python, Twilio, Deepgram and WebSockets.**

A phone-based AI assistant prototype designed to demonstrate how natural voice conversations can trigger business actions. Instead of navigating a fixed phone menu, callers can ask questions, request a sample order and check its status.

![Python](https://img.shields.io/badge/Python-3.13+-3776AB)
![Twilio](https://img.shields.io/badge/Twilio-Media%20Streams-F22F46)
![Deepgram](https://img.shields.io/badge/Deepgram-Voice%20Agent-00A88E)
![WebSockets](https://img.shields.io/badge/WebSockets-Async%20Streaming-17324D)

## Business value

| Capability | Example application |
| --- | --- |
| Natural phone conversations | Customer support and inbound inquiries |
| Function calling | Connect conversation to business logic |
| Sample order creation | Capture structured requests by voice |
| Order lookup | Retrieve existing sample orders |
| Interruption handling | Allow callers to interrupt agent playback |

The repository implements a pharmacy-themed demonstration with a local sample catalog and in-memory order storage. It is not a clinical assistant, licensed pharmacy service or production ordering platform. Receptionist, appointment booking and CRM integrations are potential extensions, not implemented features.

## Architecture

```mermaid
flowchart LR
    A[Caller] <-->|Phone audio| B[Twilio Media Streams]
    B <-->|Secure WebSocket| C[Python async server]
    C <-->|Audio and events| D[Deepgram Voice Agent]
    D --- E[Speech recognition / LLM / TTS]
    C <-->|Function calls and results| F[Sample business functions]
    F --- G[In-memory catalog and orders]
```

The Python server bridges Twilio and Deepgram, buffers incoming audio, dispatches tool requests to local functions, and sends synthesized audio back to Twilio. The configured audio format is 8 kHz mu-law. When Deepgram emits a caller-speaking event, the server sends a clear event to Twilio to interrupt queued playback.

## Example interaction

*Illustrative scenario, not a recorded transcript or live test result.*

1. A caller asks about a sample catalog item.
2. The agent requests product information using a registered function.
3. The caller requests a sample order and confirms the details.
4. The application creates an in-memory order record and returns its ID.
5. The caller can ask about that order using its ID.

## Technology stack

- Python 3.13+ and asyncio
- Twilio Programmable Voice / Media Streams
- Deepgram Voice Agent API (Nova-3 speech recognition and Aura speech synthesis in the included configuration)
- OpenAI GPT-4o mini through Deepgram's configured model provider
- WebSockets and JSON function schemas
- python-dotenv for environment configuration

## Key files

| File | Responsibility |
| --- | --- |
| [main.py](main.py) | Async audio bridge, event processing and function dispatch |
| [config.json](config.json) | Agent prompt, audio format, model settings and tool definitions |
| [pharmacy_functions.py](pharmacy_functions.py) | Sample catalog, order creation and order lookup |
| [pyproject.toml](pyproject.toml) | Python version and dependencies |

## Local setup

Prerequisites: Python 3.13+, a Deepgram account with Voice Agent access, a Twilio phone number configured for voice, and a secure public WebSocket tunnel for local development. API usage may incur charges.

```bash
git clone https://github.com/Kavintha-Wijesinghe/Python-Realtime-Voice-Agent-Deepgram-Twilio-with-Function-Calling.git
cd Python-Realtime-Voice-Agent-Deepgram-Twilio-with-Function-Calling
python -m venv .venv
```

Activate the environment:

- Windows PowerShell: `.\.venv\Scripts\Activate.ps1`
- macOS/Linux: `source .venv/bin/activate`

Install the dependencies declared in the project:

```bash
python -m pip install "python-dotenv>=1.1.1" "websockets>=15.0.1"
```

Create a local `.env` file in the project root:

```dotenv
DEEPGRAM_API_KEY=your_deepgram_api_key
```

Never commit actual credentials. Check model availability and account configuration in Deepgram before running.

Start the server from the project directory:

```bash
python main.py
```

The server listens on localhost port 5000. For a local development test, expose it using a secure tunnel such as ngrok:

```bash
ngrok http 5000
```

Configure the Twilio number's incoming voice webhook using a TwiML Bin or equivalent TwiML response:

```xml
<Response>
  <Connect>
    <Stream url="wss://YOUR-PUBLIC-HOST/twilio"/>
  </Connect>
</Response>
```

Replace the placeholder with the actual tunnel host. Use **Connect/Stream**, not Start/Stream, because the application sends audio back into the call. See [Twilio Media Streams documentation](https://www.twilio.com/docs/voice/media-streams).

## Function calling

| Function | Purpose |
| --- | --- |
| `get_drug_info` | Look up sample catalog information |
| `place_order` | Create a sample order with predefined quantity |
| `lookup_order` | Retrieve a sample order by ID |

The agent sends structured arguments; Python dispatches the request through the function map and returns a serialized result. Unknown functions and function execution errors have error responses.

## Testing and demonstration

For a genuine demonstration, call the configured Twilio number using test data, ask about a catalog item, place a sample order, retrieve its ID, and interrupt the agent during playback. Verify that audio works in both directions and that function results match the local data. No live recording or measured latency benchmark is included in this README.

## Limitations and production considerations

- Orders are stored in memory and are lost when the process restarts.
- Live API compatibility and end-to-end call performance need testing in the target environment.
- Before public deployment, implement Twilio request authentication, bounded queues, task cancellation and reconnect handling, robust argument validation, persistent storage, rate limits and privacy-safe logging.
- Do not use real customer or medical data in this demonstration. Real regulated workflows require appropriate authorization, security, professional oversight and compliance review.

## Documentation

- [Twilio Media Streams](https://www.twilio.com/docs/voice/media-streams)
- [Deepgram Voice Agent documentation](https://developers.deepgram.com/docs/voice-agent)
- [Python asyncio](https://docs.python.org/3/library/asyncio.html)
