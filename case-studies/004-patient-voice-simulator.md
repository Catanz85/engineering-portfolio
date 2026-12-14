
# Engineering Case Study 004

# Patient Voice Simulator (PVS)

**Catanz Technologies | Engineering Portfolio**

Conversational AI, Large Language Model Integration & Real-Time Voice Processing

## Project Information

| Field | Details |
|---|---|
| Developer | Matthew Catania |
| Project | Patient Voice Simulator |
| Abbreviation | PVS |
| Project Type | Pretty Good AI Engineering Challenge |
| Development Method | AI-Assisted Software Engineering |
| Primary Language | Python |
| Engineering Focus | Conversational AI and Service Integration |
| Source Code | Public |
| Validation Environment | Local Development |
| Application Classification | Engineering Simulation |

---

## 1. Executive Summary

Patient Voice Simulator is a conversational AI engineering project developed as part of the Pretty Good AI engineering challenge.

The application integrates speech recognition, large language model processing, speech synthesis and voice activity detection into an interactive voice agent.

The project demonstrates the integration of multiple AI services, conversational session management, structured interaction testing and technical evaluation of AI-generated behavior.

Development emphasized functional requirements, service integration, conversational accuracy and evidence-based validation.

The application is an engineering simulation and is not represented as a production healthcare system.

## 2. Engineering Problem

Conversational AI applications require multiple independent technologies to operate together within a coherent interaction.

A functional voice agent must receive spoken input, interpret speech, process conversational context, generate appropriate responses and deliver those responses through synthesized speech.

These capabilities introduce engineering challenges involving:

- Integration of independent AI services.
- Conversational context management.
- Voice activity detection.
- Speech recognition and synthesis.
- Multi-turn interaction.
- Session lifecycle management.
- Technical failure identification.
- Evaluation of AI-generated responses.

Patient Voice Simulator was developed to investigate and demonstrate these capabilities within a controlled simulation environment.

## 3. Engineering Objectives

The project focused on the following objectives:

- Establish a functional conversational AI agent.
- Integrate speech-to-text processing.
- Integrate large language model processing.
- Integrate text-to-speech generation.
- Incorporate voice activity detection.
- Support multi-turn conversations.
- Simulate patient appointment scheduling dialogue.
- Validate session termination behavior.
- Generate conversation transcripts.
- Evaluate conversational behavior.
- Identify technical defects and unexpected responses.

## 4. Conceptual System Architecture

```mermaid
flowchart TD
    A[Simulated User Interaction] --> B[LiveKit Agent]
    B --> C[Silero Voice Activity Detection]
    C --> D[Deepgram Speech-to-Text]
    D --> E[Conversation Processing]
    E --> F[Groq LLM]
    F --> G[Generated Response]
    G --> H[Deepgram Text-to-Speech]
    H --> I[Spoken Response]
    I --> A
    B --> J[Session Management]
    E --> K[Conversation Transcript]
    K --> L[Human Evaluation and Validation]
```

This diagram represents a conceptual overview of the conversational AI processing pipeline based on documented project capabilities. It is not an exact source-code-derived component diagram.

## 5. Technology Stack

| Category | Technologies and Capabilities |
|---|---|
| Programming Language | Python |
| Agent Framework | LiveKit Agents |
| Speech Recognition | Deepgram Speech-to-Text |
| Speech Synthesis | Deepgram Text-to-Speech |
| LLM Processing | Groq |
| Voice Activity Detection | Silero VAD |
| AI Architecture | Conversational AI |
| Integration | Multiple AI Service Providers |
| Session Management | Conversational Lifecycle |
| Evaluation | Transcript Review and Interaction Testing |
| Development Tools | VS Code, AI-Assisted Development Tools |
| Version Control | Git, GitHub |

## 6. Engineering Responsibilities

| Engineering Activity | Responsibility |
|---|---|
| Requirements Engineering | Establish conversational and functional expectations |
| Application Architecture | Define the voice agent and service integration approach |
| AI Integration | Integrate speech processing and LLM capabilities |
| Voice Processing | Configure and evaluate voice interaction behavior |
| Session Management | Validate conversational session lifecycle |
| Prompt Development | Establish expected conversational behavior |
| Software Testing | Conduct multi-turn interaction testing |
| Defect Investigation | Identify unexpected technical and conversational behavior |
| AI Evaluation | Review responses and conversation transcripts |
| Documentation | Record development and verification results |

## 7. Engineering Challenge: Multi-Service AI Integration

### 7.1 Problem

A conversational voice agent requires several independent services to cooperate during a single interaction.

Speech recognition, language processing, voice activity detection and speech synthesis each contribute to the overall behavior of the application.

Successful integration requires more than verifying that each individual service operates independently.

The complete interaction must also behave consistently.

### 7.2 Engineering Approach

Patient Voice Simulator incorporated LiveKit Agents as the conversational agent framework.

The application integrated:

- Deepgram for speech recognition.
- Groq for large language model processing.
- Deepgram for speech synthesis.
- Silero for voice activity detection.

Local interaction testing was used to evaluate the combined behavior of these components.

### 7.3 Demonstrated Outcome

The integrated application supported local multi-turn conversational interactions and simulated appointment scheduling dialogue.

This demonstrated functional integration of multiple AI and voice-processing technologies within a conversational application.

## 8. Conversational AI Workflow

The conceptual interaction lifecycle consists of:

1. Receive spoken user input.
2. Detect voice activity.
3. Convert speech into text.
4. Process conversational context.
5. Generate a response using a large language model.
6. Convert the response into synthesized speech.
7. Continue or terminate the conversational session.
8. Preserve interaction transcripts for evaluation.

```mermaid
flowchart LR
    A[Speech Input] --> B[Speech Recognition]
    B --> C[LLM Processing]
    C --> D[Response Generation]
    D --> E[Speech Synthesis]
    E --> F[Voice Output]
```

Conversational behavior was evaluated through local interaction testing rather than assumed to be correct solely because the integrated services were operational.

## 9. Software Quality and AI Evaluation

Validation focused on the observable behavior of the integrated application.

### Documented Verification Activities

| Verification Activity | Result |
|---|---|
| Multiple AI Service Integration | Demonstrated |
| Local Multi-Turn Conversation | Validated |
| Simulated Appointment Scheduling Dialogue | Tested |
| Conversational Session Termination | Validated |
| Conversation Transcript Export | Demonstrated |

The validation process included evaluating whether the application could maintain a conversational interaction and complete the expected session behavior.

Conversation transcripts provided an additional means of reviewing AI-generated responses and investigating unexpected behavior.

No unsupported quantitative accuracy, latency or reliability metrics are claimed.

## 10. AI-Assisted Engineering Methodology

AI-assisted development tools supported implementation, service integration and technical investigation.

My responsibilities included:

- Defining application requirements.
- Establishing integration objectives.
- Directing software implementation.
- Reviewing generated implementation.
- Evaluating conversational behavior.
- Investigating technical defects.
- Testing expected interactions.
- Reviewing exported transcripts.
- Documenting engineering outcomes.

The project emphasized human-directed engineering and evaluation rather than unrestricted reliance on AI-generated implementation.

## 11. Relationship to Professional AI Evaluation

Patient Voice Simulator demonstrates technical capabilities that complement my professional AI model evaluation experience.

| Professional AI Evaluation Capability | Application to Conversational AI |
|---|---|
| Rubric-Based Assessment | Evaluate expected conversational behavior |
| Comparative Output Evaluation | Investigate differences in generated responses |
| Error Identification | Detect incorrect or unexpected responses |
| Edge-Case Analysis | Investigate unusual conversational interactions |
| Data Quality Assurance | Review generated transcripts |
| Analytical Judgment | Evaluate functional and technical behavior |
| Written Evaluation Rationale | Document observed issues and outcomes |

This combination of development and evaluation experience supports an understanding of both AI application integration and AI output quality.

## 12. Engineering Lessons

Patient Voice Simulator demonstrates several important applied AI engineering principles:

- Successful AI integration requires validation of the complete application workflow.
- Individual service functionality does not guarantee correct combined behavior.
- Conversational applications require structured multi-turn testing.
- AI-generated responses require human evaluation.
- Session lifecycle behavior is an important functional requirement.
- Conversation transcripts support reproducible review and defect investigation.
- AI application capabilities should be distinguished from production readiness.
- Documented verification provides stronger evidence than implementation claims alone.

## 13. Engineering Outcome

Patient Voice Simulator demonstrates practical applied AI engineering experience across conversational AI, large language model integration, voice processing and software validation.

Key demonstrated capabilities include:

- Python application development.
- Conversational AI architecture.
- Large language model integration.
- Speech-to-text integration.
- Text-to-speech integration.
- Voice activity detection.
- Multi-service AI integration.
- Conversational session management.
- Multi-turn interaction testing.
- Transcript generation.
- AI output evaluation.
- AI-assisted software engineering.

The project provides public engineering evidence of practical AI application development and integrated system testing.

## 14. Public Engineering Evidence

- [Patient Voice Simulator GitHub Repository](https://github.com/Catanz85/patient-voice-simulator)
- [Developer GitHub Profile](https://github.com/Catanz85)

## 15. Project Limitations and Responsible AI

Patient Voice Simulator is an engineering simulation developed as part of an AI engineering challenge.

The application is not represented as:

- A production healthcare application.
- A medically validated AI system.
- A clinical decision-support system.
- A certified healthcare compliance solution.
- A replacement for qualified healthcare personnel.

Documented validation reflects local development and simulated interaction testing.

Production scalability, clinical accuracy, healthcare regulatory compliance and production deployment readiness have not been established by the documented verification activities.

---

[Return to Engineering Portfolio](../README.md)

**Catanz Technologies**

*Requirements. Architecture. Implementation. Verification.*
