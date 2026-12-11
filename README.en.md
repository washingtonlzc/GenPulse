<div align="center">

<img src="gen-pulse-logo.png" width="320" alt="GenPulse">

# GenPulse

### Data-informed and AI-assisted preparation for Brazil's Bar Exam

**Washington Campos** · Founder, Product & Engineering<br>
**Status** · First-phase preparation in production. Second-phase preparation in development.

[Português](README.md) · [Official website](https://genpulse.com.br) · [Student platform](https://estudante.genpulse.com.br/login)

</div>

## In brief

**GenPulse** helps Brazilian Bar Exam (OAB) candidates turn their performance in practice questions and mock exams into study decisions. It combines past exam questions, an initial assessment, adaptive weekly study plans and **GenAI**, an assistant that uses the student's study context to guide practice and review.

## My role

I'm **Washington Campos, founder of GenPulse**. I work across product conception, study journey design and full-stack engineering, from the React student experience to the content, analytics and AI services. My work includes deciding which evidence supports a recommendation, overseeing question bank changes and defining boundaries for AI tutoring, privacy and content governance.

## Product and delivery status

| Feature | Experience | Status |
|---|---|---|
| Diagnostic and weekly study plan | Initial assessment and suggested practice and review tasks based on study history. | ✅ First phase |
| Question bank and mock exams | Official past questions, timed and untimed practice, past exam simulations and generated mocks based on the exam blueprint. | ✅ First phase |
| Performance and review | Accuracy, pace, subject-level history, mistake review and confidence ratings. | ✅ First phase |
| GenAI and GenCoach | Contextual tutoring and study guidance informed by recent learning activity. | ✅ First phase |
| Legislation and summaries | A browsable legal reference and study summaries with saved materials. | ✅ First phase |
| Content governance and psychometrics | Question and answer key review supported by periodic, read-only item audits. | ✅ Internal operations |
| Second-phase preparation | Planned preparation for written submissions, discursive questions and legal reasoning. | 🛠️ In development. Current onboarding opens the first phase |

![GenPulse legislation and study summaries screen with a legal article open](capturas/legislacao-e-resumos.webp)

## Architecture and engineering

| Layer | Responsibility |
|---|---|
| Presentation | React student platform and administration, with feature-specific ViewModels |
| Application | Node.js/Express API, study plans, GenAI and GenCoach |
| Data and integrations | PostgreSQL, repositories and legal references |
| Domain | Exam questions, attempts and study evidence |

**Study telemetry** combines signals such as response time, accuracy, unanswered items and attempt history. Recommendations depend on the available evidence.

**GenAI** retrieves relevant legal and educational context for tutoring. **GenCoach** uses recent results and activity to guide the next study step. Exam attempts retain the context of the questions presented to the student.

**Question quality** is assessed through descriptive measures from classical test theory, including item difficulty and answer-option behavior. Staff review flagged items against official exams. The audit is read-only and separate from student scoring.

## How candidates use it

**Initial assessment → Practice or mock exam → Review performance → Choose the next study task**

Candidates can revisit mistakes, consult legislation, ask GenAI for help and use the weekly plan to prioritize practice.

## Privacy, operations and roadmap

The platform uses authenticated sessions, separate student and administrative roles, and records acceptance of terms. Access to study history remains scoped to the account. AI assistance applies access and context boundaries within the educational experience. Docker and GitHub Actions support builds, checks and deployments.

The roadmap includes broader question explanations, continued calibration of study recommendations and question quality, and development of the second-phase writing experience.

## About this repository

This public showcase documents the product and its architecture. The production implementation is kept in a private repository.

*Updated December 11, 2026.*
