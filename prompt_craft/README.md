<div align="center">
  <h1>PromptCraft</h1>
  <p>
    <em>Structured Generative AI Prompt Engineering Builder — Applied Cloud &amp; AI (SENAI · Google Cloud)</em><br>
    <em>Construtor Estruturado de Prompts para IA Generativa — Cloud &amp; IA Aplicadas (SENAI · Google Cloud)</em>
  </p>
  <p>
    <a href="https://developer.mozilla.org/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" /></a>
    <a href="https://developer.mozilla.org/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" /></a>
    <a href="https://developer.mozilla.org/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" /></a>
    <a href="https://cloud.google.com/docs"><img src="https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Google Cloud" /></a>
    <a href="https://git-scm.com/doc"><img src="https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white" alt="Git" /></a>
    <a href="https://docs.github.com/"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
    <a href="https://gemini.google.com/"><img src="https://img.shields.io/badge/Google%20Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Google Gemini" /></a>
    <a href="https://antigravity.google/"><img src="https://img.shields.io/badge/Antigravity-00B86B?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Antigravity" /></a>
    <a href="https://johnathanpereira.com.br/"><img src="https://img.shields.io/badge/Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  </p>
  <p>
    <a href="#english">English</a> | <a href="#portuguese">Português</a>
  </p>
</div>

---

<div id="english"></div>

## Engineering Snapshot

| 01 / Operational Problem | 02 / Applied Theory | 03 / Verification &amp; Craft |
| :--- | :--- | :--- |
| Eliminate vague one-line prompts that produce inconsistent or hallucinated LLM outputs. | Apply **SENAI · Google Cloud Generative AI** prompt anatomy (Persona, Objective, Context, Format). | Client-side builder validating required context before assembling copy-ready prompts. |

## Problem &amp; Applied Theory

> Grounded in **SENAI · Fundamentals of Generative AI (Google Cloud)**, PromptCraft turns prompt-engineering theory into a **structured 4-field builder** (`Persona`, `Objective`, `Context`, `Format`) with validation and instant clipboard copy.

## Architecture &amp; Tech X-Ray

| Module | Responsibility | Key Symbols |
| :--- | :--- | :--- |
| `index.html` | 4-pillar prompt form and live preview container | `DOM layout` |
| `style.css` | Modern dark UI and action buttons | `UI styles` |
| `app.js` | Field validation, prompt assembly, clipboard copy, and reset | `generatePrompt, copyPrompt, clearFields` |

<details>
<summary><strong>Tech X-Ray — Execution &amp; Component Flow (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Fields["Persona + Objective + Context + Format"] --> Val["generatePrompt()"]
    Val --> Out["Structured Prompt Preview"]
    Out --> Copy["copyPrompt()"]
```

</details>

## Operational Flow

```mermaid
flowchart TD
    Fill["Fill Prompt Fields"] --> Guard{"Context & Objective present?"}
    Guard -- No --> Warn["Alert missing required context"]
    Guard -- Yes --> Build["Assemble delimited prompt & enable Copy"]
```

## Domain Contract &amp; Guardrails

| Operation / Rule | Precondition | Effect | Guardrail |
| :--- | :--- | :--- | :--- |
| `generatePrompt()` | Non-empty Objective and Context | Outputs structured multi-section prompt | Blocks incomplete prompt generation |
| `copyPrompt()` | Generated prompt text | Copies to clipboard | Provides instant copy confirmation |
| `clearFields()` | Any form state | Resets all inputs and preview | Clean slate for next prompt |

## How to Run (Local Deploy)

```powershell
start index.html
```

<details>
<summary><strong>Verified Local Behavior</strong></summary>

```text
Runs offline in any browser; enforces minimum context and outputs copy-ready structured prompts.
```

</details>

> [!NOTE]
> **Scope &amp; Evolution:** Pure HTML5/CSS3/JS. Can be extended with preset templates and Vertex AI / Gemini API test runner.

<br/><hr/><br/>

<div id="portuguese"></div>

## Resumo de Engenharia

| 01 / Dor Operacional | 02 / Teoria Aplicada | 03 / Verificação e Qualidade |
| :--- | :--- | :--- |
| Evitar prompts vagos de uma linha que geram respostas inconsistentes em LLMs. | Aplicar anatomia de prompt (**SENAI · Google Cloud IA Generativa**: Persona, Objetivo, Contexto, Formato). | Construtor client-side validando contexto mínimo antes de montar o prompt final. |

## Problema Real e Base Teórica

> Baseado em **SENAI · Fundamentos de IA Generativa (Google Cloud)**, o PromptCraft transforma teoria de engenharia de prompts em um **construtor estruturado em 4 blocos** (`Persona`, `Objetivo`, `Contexto`, `Formato`) com validação e cópia direta.

## Arquitetura &amp; Raio-X Técnico

| Módulo | Responsabilidade | Símbolos Principais |
| :--- | :--- | :--- |
| `index.html` | Formulário nos 4 pilares e painel de pré-visualização | `Estrutura DOM` |
| `style.css` | Interface escura moderna e botões de ação | `Estilos UI` |
| `app.js` | Validação de campos, montagem do prompt, cópia e limpeza | `generatePrompt, copyPrompt, clearFields` |

<details>
<summary><strong>Raio-X Técnico — Fluxo de Execução e Componentes (Mermaid)</strong></summary>

```mermaid
flowchart LR
    Fields["Persona + Objetivo + Contexto + Formato"] --> Val["generatePrompt()"]
    Val --> Out["Prompt Estruturado"]
    Out --> Copy["copyPrompt()"]
```

</details>

## Fluxo Operacional

```mermaid
flowchart TD
    Fill["Preencher Campos"] --> Guard{"Contexto e Objetivo preenchidos?"}
    Guard -- Não --> Warn["Alertar campo obrigatório"]
    Guard -- Sim --> Build["Montar prompt delimitado e liberar Cópia"]
```

## Contrato de Domínio e Travas

| Operação / Regra | Pré-condição | Efeito | Trava (`Guardrail`) |
| :--- | :--- | :--- | :--- |
| `generatePrompt()` | Objetivo e Contexto preenchidos | Gera prompt estruturado em seções | Bloqueia geração sem contexto |
| `copyPrompt()` | Texto gerado presente | Copia para área de transferência | Confirma cópia na interface |
| `clearFields()` | Qualquer estado do formulário | Limpa entradas e preview | Reinicia fluxo com segurança |

## Como Executar (Deploy Local)

```powershell
start index.html
```

<details>
<summary><strong>Comportamento Local Verificado</strong></summary>

```text
Roda offline em qualquer navegador; exige contexto mínimo e gera prompts estruturados prontos para cópia.
```

</details>

> [!NOTE]
> **Escopo e Evolução:** HTML5/CSS3/JS puros. Pode evoluir com biblioteca de presets e testes diretos via Gemini API / Vertex AI.

<br/>

<div align="center">
  <a href="https://github.com/JohnathanWellPer/senai-fundamentos_de_inteligencia_artificial_generativa_-_google_cloud">
    <img src="https://img.shields.io/badge/Return_to_SENAI_Root-D97706?style=for-the-badge&logo=googlegemini&logoColor=white" alt="Return to SENAI Root" />
  </a>
  <a href="https://johnathanpereira.com.br/">
    <img src="https://img.shields.io/badge/Official_Portfolio-0044FF?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Portfolio" />
  </a>
  <a href="https://github.com/JohnathanWellPer/univesp-tecnologia_da_informacao">
    <img src="https://img.shields.io/badge/Bachelor_of_Information_Technology_(UNIVESP)-7A1C24?style=for-the-badge&logo=googlescholar&logoColor=white" alt="Bachelor of Information Technology (UNIVESP)" />
  </a>
  <a href="https://github.com/JohnathanWellPer/etec-desenvolvimento_de_sistemas">
    <img src="https://img.shields.io/badge/Systems_Development_(ETEC)-B20000?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Systems Development (ETEC)" />
  </a>
</div>
