# 🌤️ Weather AI Agent — Agentic AI with Amazon Bedrock & Claude

> A command-line AI agent that fetches real-time weather forecasts using an agentic workflow powered by **Claude 4.5 Sonnet** on **Amazon Bedrock**.

---

## 📋 Table of Contents

- [Why an Agentic Workflow?](#-why-an-agentic-workflow)
- [How It Works](#-how-it-works)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Capabilities](#-capabilities)
- [Getting Started](#-getting-started)
- [Usage & Test Cases](#-usage--test-cases)
- [Project Structure](#-project-structure)

---

## 🤔 Why an Agentic Workflow?

A standard LLM call alone **cannot** accurately answer "What is the weather in Seattle right now?" — and here's why:

| Problem | Explanation |
|---|---|
| **No real-time data** | LLMs are trained on static datasets with a knowledge cutoff. Weather changes by the minute. |
| **No internet access** | A vanilla LLM cannot reach out to external APIs or live data sources on its own. |
| **Static responses** | Without tools, an LLM can only generate plausible-sounding but potentially outdated or hallucinated forecasts. |

An **agentic workflow** solves all of this by giving the LLM *agency* — the ability to plan actions, call external tools, process the results, and deliver a grounded, accurate response. The LLM stops being just a text generator and becomes an intelligent orchestrator.

In this project, the agent:
1. **Thinks** — interprets any location description (city name, ZIP code, natural language) into coordinates
2. **Acts** — calls the National Weather Service (NWS) API to retrieve live forecast data
3. **Reasons** — processes the raw JSON response into a human-friendly summary
4. **Responds** — delivers an accurate, real-time weather report to the user

Without this agentic loop, you'd get guesswork. With it, you get facts.

---

## ⚙️ How It Works

The agent follows a **6-step sequential pipeline** on every request:

```
User Input (location)
        │
        ▼
┌───────────────────────────────┐
│  Step 1: AI Planning          │  Claude interprets the location & generates
│  (generate_weather_api_calls) │  the correct NWS Points API URL
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│  Step 2: Points API Call      │  curl → https://api.weather.gov/points/LAT,LON
│  (execute_curl_command)       │  Returns grid metadata for the location
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│  Step 3: Extract Forecast URL │  Parses JSON to get the forecast endpoint URL
│  (get_forecast_url_from_...)  │
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│  Step 4: Forecast API Call    │  curl → NWS Forecast URL
│  (execute_curl_command)       │  Returns full multi-day forecast JSON
└───────────────┬───────────────┘
                │
                ▼
┌───────────────────────────────┐
│  Step 5: AI Analysis          │  Claude converts raw JSON into a
│  (process_weather_response)   │  clear, readable weather summary
└───────────────┬───────────────┘
                │
                ▼
        Formatted Weather Report
```

### Key Design Decisions

- **Two-stage NWS API pattern**: The NWS requires a Points API call first to resolve a lat/lon into a forecast grid, before the actual forecast can be fetched. The agent handles this automatically.
- **AI for fuzzy input resolution**: Instead of requiring precise coordinates, Claude translates any human description ("largest city in California", "national park near Homestead") into valid coordinates — something rigid rule-based systems cannot do.
- **AI for output summarization**: Raw NWS JSON is verbose and technical. Claude post-processes it into actionable, easy-to-read summaries.

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    User (CLI Interface)                      │
└─────────────────────────┬───────────────────────────────────┘
                          │ location input
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                  weather_agent_cli.py                        │
│                                                              │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              run_weather_agent()                     │    │
│  │              (Orchestration Layer)                   │    │
│  └──────┬──────────────┬──────────────────┬────────────┘    │
│         │              │                  │                  │
│         ▼              ▼                  ▼                  │
│  ┌─────────────┐ ┌───────────────┐ ┌───────────────────┐   │
│  │   Planning  │ │    Action     │ │     Analysis      │   │
│  │             │ │               │ │                   │   │
│  │ generate_   │ │ execute_curl_ │ │ process_weather_  │   │
│  │ weather_    │ │ command()     │ │ response()        │   │
│  │ api_calls() │ │               │ │                   │   │
│  └──────┬──────┘ └───────┬───────┘ └─────────┬─────────┘   │
│         │                │                   │              │
└─────────┼────────────────┼───────────────────┼──────────────┘
          │                │                   │
          ▼                ▼                   ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│  Amazon Bedrock │ │  NWS Points API │ │  Amazon Bedrock │
│  Claude 4.5     │ │  + Forecast API │ │  Claude 4.5     │
│  Sonnet         │ │  (Real-time)    │ │  Sonnet         │
│  (Planning)     │ │                 │ │  (Summarization)│
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

### Core Agentic Patterns Demonstrated

| Pattern | Implementation |
|---|---|
| **Planning** | Claude reasons about user input and generates the correct API endpoint |
| **Tool Use** | Agent calls external APIs using `subprocess` + `curl` |
| **Observation** | Agent parses API responses to extract actionable data |
| **Reasoning** | Claude processes raw structured data into natural language |
| **Iterative Action** | Two sequential API calls — Points API feeds into Forecast API |
| **Error Handling** | Each step validates results before proceeding |

---

## 🛠️ Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| **AI Model** | Claude 4.5 Sonnet | Location reasoning & forecast summarization |
| **AI Platform** | Amazon Bedrock (`bedrock-runtime`) | Managed, serverless LLM inference |
| **AWS SDK** | `boto3` | Python client for Amazon Bedrock |
| **HTTP Client** | `curl` via `subprocess` | Making requests to the NWS API |
| **Weather Data** | National Weather Service API (api.weather.gov) | Free, real-time US weather forecasts |
| **Language** | Python 3.x | Agent implementation |
| **Region** | `us-west-2` | Amazon Bedrock deployment region |

### Why Amazon Bedrock over SageMaker?

Bedrock is a **fully managed, serverless** service — no infrastructure to provision, no ML platform to maintain. For an application that consumes foundation models via API, Bedrock provides the least operational overhead. SageMaker is better suited for teams that need to train and deploy custom models.

---

## ✨ Capabilities

### 🗺️ Flexible Location Input
The agent understands a wide variety of location formats — no need for precise coordinates:

- **City names** → `"Seattle"`, `"New York City"`, `"Austin"`
- **ZIP codes** → `"90210"`, `"10001"`
- **Natural language** → `"National park near Homestead in Florida"`
- **Relative descriptions** → `"Largest city in California"`
- **State centers** → `"Texas"`, `"Montana"`

### 🌦️ Comprehensive Forecast Output
Each weather report includes:
- Current conditions and today's forecast
- 2–3 day outlook with temperature, precipitation, and wind details
- Notable weather patterns or active alerts
- Human-readable formatting suitable for activity planning

### 🔁 Continuous Interaction
The agent runs in a loop, allowing users to query multiple locations in a single session without restarting.

### 🛡️ Robust Error Handling
Every step in the pipeline validates its output before proceeding:
- Invalid or unresolvable locations are caught gracefully
- API timeouts (30s) are handled without crashing
- Malformed API responses produce clear error messages

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- AWS account with Amazon Bedrock access
- Claude 4.5 Sonnet enabled in `us-west-2`
- AWS credentials configured (`~/.aws/credentials` or environment variables)
- `curl` available in your system PATH

### Installation

```bash
# Clone the repository
git clone https://github.com/your-username/weather-ai-agent.git
cd weather-ai-agent

# Install dependencies
pip install boto3
```

### AWS Configuration

```bash
aws configure
# Enter your AWS Access Key ID, Secret Access Key, and set region to us-west-2
```

### Run the Agent

```bash
python weather_agent_cli.py
```

---

## 🧪 Usage & Test Cases

```
🌤️ Welcome to the Weather AI Agent!
🔍 Enter a location name or description (or 'quit' to exit):
```

| Input | What It Tests |
|---|---|
| `Seattle` | Standard major city lookup |
| `90210` | ZIP code → location resolution |
| `New York City` | City name variation handling |
| `National park near Homestead in Florida` | Natural language description |
| `Largest City in California` | Implicit location reasoning |
| `quit` | Graceful exit |

---

## 📁 Project Structure

```
agentic-ai-workshop/
└── weather_agent_cli.py       # Main agent — all logic in a single file
    ├── call_claude_sonnet()          # Bedrock/Claude API interface
    ├── execute_curl_command()        # HTTP tool (agent's "hands")
    ├── generate_weather_api_calls()  # AI planning (agent's "brain")
    ├── get_forecast_url_from_points_response()  # Response parser
    ├── process_weather_response()    # AI summarization
    └── run_weather_agent()           # Main orchestration loop
```

---

## 📝 Notes

- The NWS API only covers **US locations**. International locations are not supported.
- The NWS API is free and requires no API key.
- Claude is called **twice** per request: once to plan the API call, once to summarize the result. Both calls consume Bedrock tokens.

---

*Built as part of the Agentic AI Workshop — demonstrating core agentic AI patterns with Amazon Bedrock and Claude.*
