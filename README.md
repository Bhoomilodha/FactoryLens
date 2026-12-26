# FactoryLens | Industrial Analytics & AI-Powered Predictive Maintenance

**Monitor. Analyze. Prevent.**

FactoryLens is an industrial analytics platform designed to help manufacturing teams monitor machine performance, investigate equipment conditions, and organize maintenance operations through a unified dashboard.

It combines machine-level analytics, operational monitoring, preventive maintenance workflows, and a locally integrated Large Language Model (LLM) to turn equipment telemetry into understandable diagnostic reports and actionable maintenance insights.

---

## Overview

In manufacturing environments, machine failures can interrupt production, increase maintenance costs, and affect operational efficiency. FactoryLens addresses this challenge by bringing machine health information, performance indicators, and maintenance workflows into one interface.

Rather than presenting sensor readings as isolated numbers, the platform helps users explore machine conditions and understand potential operational issues through data-driven analysis and AI-generated explanations.

## Key Features

### 1. Executive Dashboard
- Centralized view of industrial machine performance.
- Key Performance Indicators (KPIs) for monitoring operational health.
- Interactive charts for understanding machine conditions and failure patterns.
- Filtering and exploration of equipment-related information.

### 2. Machine Explorer
- Individual machine investigation using Product IDs.
- Detailed inspection of available sensor measurements.
- Visibility into machine health, failure indicators, and operating conditions.
- Access to machine-specific diagnostic information.

### 3. AI Maintenance Assistant (LLM Integration)

One of the core components of FactoryLens is its locally hosted AI Maintenance Assistant, powered by Ollama.

The assistant uses machine telemetry as contextual input to generate structured diagnostic reports.

**How the LLM integration works:**

1. The user selects a machine for investigation.
2. Relevant sensor readings and machine information are collected from the active dataset.
3. The application inserts these values into a predefined system prompt.
4. The prompt is sent to a locally running Ollama model through its HTTP API.
5. The model generates a structured diagnostic response.
6. The application displays the generated report in the interface.

**AI capabilities include:**
- Explaining unusual machine readings in understandable language.
- Examining relationships between temperature, torque, RPM, and tool wear.
- Identifying possible causes of machine warnings using available telemetry.
- Generating prioritized maintenance suggestions.
- Providing relevant safety reminders and maintenance precautions.
- Producing structured diagnostic summaries instead of unorganized conversational responses.

### 4. Prompt Engineering & Context Management

FactoryLens uses a structured prompting approach to make AI responses relevant to the selected machine.

The prompt is organized around:

- **Role Definition:** Establishing an industrial maintenance and reliability engineering context.
- **Dynamic Context Injection:** Supplying actual machine readings instead of relying on generic prompts.
- **Domain Constraints:** Defining the meaning of important sensor measurements and their operating limits.
- **Output Formatting:** Requesting consistent sections for summaries, anomaly analysis, recommendations, and safety directives.
- **Hallucination Guardrails:** Restricting the model to the supplied telemetry and requiring it to acknowledge missing information.

This approach helps keep the generated reports focused, consistent, and connected to the machine being investigated.

### 5. Work Order Console
- Centralized maintenance work order management.
- Work order creation and status tracking.
- Technician and maintenance activity organization.
- Historical visibility into maintenance operations.
- Exportable maintenance documentation.

### 6. Preventive Maintenance
- Maintenance schedule management.
- Frequency-based maintenance planning.
- Technician assignment and calendar-based organization.
- Overdue maintenance visibility.
- Maintenance checklists and historical records.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend & Application Framework | Streamlit |
| Data Processing | Pandas, NumPy |
| Data Visualization | Plotly |
| Interactive Data Tables | Streamlit-AgGrid |
| Large Language Model Runtime | Ollama |
| LLM Communication | REST API, HTTP Requests |
| Data Format | CSV |
| Report Generation | ReportLab |

---

## LLM Architecture

The AI Maintenance Assistant follows a local inference architecture.

```text
        User selects a machine
                 |
                 v
        Machine telemetry data
                 |
                 v
       Context preparation
                 |
                 v
       Structured system prompt
                 |
                 v
        Ollama REST API
                 |
                 v
          Local LLM
                 |
                 v
      Generated diagnostic report
                 |
                 v
       Streamlit report interface
```

### Why Local LLM Inference?

Ollama allows the application to run supported language models locally without depending on a paid external inference API.

This architecture provides:
- Local inference and greater control over the execution environment.
- Reduced dependence on third-party AI services.
- Flexible model selection.
- A lightweight HTTP-based integration between the application and the inference engine.

### AI Reliability Considerations

The assistant is designed as a decision-support feature, not an autonomous maintenance system.

Its prompts include boundaries intended to prevent:
- Inventing sensor measurements that were not supplied.
- Making unsupported mechanical diagnoses.
- Predicting an exact time until equipment failure.
- Treating AI-generated recommendations as a machine safety certification.

Final maintenance decisions and safety approvals must remain with qualified personnel.

---

## Dataset

FactoryLens uses the AI4I 2020 Predictive Maintenance Dataset for its machine analytics workflow.

The dataset contains industrial equipment measurements and failure-related information, including:

- Product identifiers and equipment categories.
- Air and process temperature.
- Rotational speed (RPM).
- Torque.
- Tool wear.
- Machine failure indicators.
- Individual failure-mode indicators.

These measurements provide the underlying context for the platform's analytics and AI-assisted diagnostic workflows.

---

## Project Structure

```text
FactoryLens/
│
├── .streamlit/
│
├── assets/
│   ├── logo.png
│   └── custom.css
│
├── src/
│   ├── data.py
│   └── views/
│       ├── dashboard.py
│       ├── explorer.py
│       ├── ai_assistant.py
│       ├── work_orders.py
│       └── preventive_maintenance.py
│
├── ai4i2020_ PROJECT DS.csv
├── streamlit_app.py
├── requirements.txt
│
├── factorylens_ai_assistant_spec.md
├── factorylens_ai_prompt_engineering.md
├── factorylens_ai_technical_architecture.md
├── factorylens_architecture_blueprint.md
├── factorylens_design_system.md
├── factorylens_health_audit.md
└── product_architecture_design.md
```

---

## Getting Started

### Prerequisites

Before running FactoryLens, make sure you have:

- Python 3.10 or later.
- pip package manager.
- Ollama installed.
- A supported language model downloaded through Ollama.

### 1. Clone the Repository

```bash
git clone https://github.com/Bhoomilodha/FactoryLens.git

cd FactoryLens
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Ollama

Install Ollama from:

https://ollama.com/

Start the Ollama service and download a model supported by the application's configuration.

For example:

```bash
ollama pull llama3.2:1b
```

Make sure the model name matches the one configured in the AI integration code.

### 5. Launch the Application

```bash
streamlit run streamlit_app.py
```

Streamlit will provide a local URL in the terminal. Open that URL in your browser to access FactoryLens.

### Demo Login

```text
Username: admin
Password: admin
```

*These are demonstration credentials for the current application setup, not production authentication credentials.*

---

## Design Approach

FactoryLens uses a clean, light-themed interface intended for operational dashboards.

The interface focuses on:
- Easy navigation between application modules.
- Clear presentation of machine-related information.
- Interactive charts and data exploration.
- Readable diagnostic reports.
- Consistent layouts across maintenance workflows.

The objective is to make industrial information easier to interpret without overwhelming users with unnecessary visual complexity.

---

## Future Improvements

Potential directions for extending FactoryLens include:

- Connecting real-time industrial sensor streams through MQTT or Kafka.
- Integrating IoT devices for continuous machine monitoring.
- Adding advanced remaining-useful-life (RUL) estimation models.
- Introducing historical diagnostic comparisons.
- Supporting additional LLM providers and inference backends.
- Integrating with industrial maintenance management systems.

---

## Project Information

**Project:** FactoryLens – Industrial Analytics & AI-Powered Predictive Maintenance

**Category:** AI Engineering | Industrial Analytics | LLM Applications

**Primary Focus:** Machine monitoring, maintenance workflows, and context-aware LLM integration.

**Repository:** https://github.com/Bhoomilodha/FactoryLens

---

*FactoryLens explores how industrial data analytics and locally deployed language models can work together to make machine diagnostics more accessible, structured, and actionable.*
