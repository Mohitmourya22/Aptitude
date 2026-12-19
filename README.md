# GATE-Style Practice Platform

<div align="center">

**Practice aptitude questions, track weak areas, and improve one test at a time.**

[![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS](https://img.shields.io/badge/CSS-3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![No License](https://img.shields.io/badge/license-unspecified-lightgrey.svg)](#license)

**A fast, lightweight, fully browser-based aptitude and GATE practice workspace.**

</div>

## Why this project?

Aptitude practice becomes more effective when you can:

- Practice topic-wise or in mixed tests
- Experiment with GATE-style marking and timing
- Review mistakes and marked questions
- Identify weaker topics from your performance
- Keep your progress without an account or server

This project keeps the complete experience in a single `index.html` file.

## Features

| Feature | Description |
| --- | --- |
| Topic practice | Practice Percentages, Profit & Loss, Number System, Time & Work, and more |
| MCQ and NAT | Supports single-choice multiple-choice questions and numeric-answer questions |
| Mixed tests | Generate a custom test from selected topics and question types |
| Timed mode | Configure a test timer with a GATE-style interface |
| Question palette | Navigate, mark, answer, and review questions quickly |
| Performance review | View score, attempted questions, accuracy, and detailed answer explanations |
| Mistake tracking | Revisit incorrectly answered questions without starting over |
| Weak-topic insights | See topic-wise accuracy and prioritize practice |
| Test history | Reopen or review previous test attempts |
| Dark and light themes | Switch themes with preference saved automatically |
| Local persistence | Progress and settings stay in browser `localStorage` |

## Available topics

- Percentages
- Profit & Loss
- Number System
- Time & Work
- Time & Distance
- Data Interpretation
- Blood Relations
- Problem Solving
- Venn Diagrams

## Scoring

The platform follows a GATE-inspired marking scheme:

| Question type | Correct | Incorrect | Unattempted |
| --- | ---: | ---: | ---: |
| MCQ | `+1` | `-1/3` | `0` |
| NAT | `+1` | `0` | `0` |

The interface is configurable for practice and is intended as a study aid rather than an official GATE exam simulation.

## Getting started

### Run locally

No build tools or dependencies are required.

```bash
git clone https://github.com/Mohitmourya22/Aptitude.git
cd Aptitude
```

Open `index.html` directly in your browser, or start a local server:

```bash
# Python 3
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

### Deploy with GitHub Pages

1. Open the repository **Settings**
2. Navigate to **Pages**
3. Under **Build and deployment**, select **Deploy from a branch**
4. Choose the `main` branch and `/ (root)` folder
5. Save and open the generated GitHub Pages URL

## Project structure

```text
Aptitude/
├── index.html   # Application UI, question data, logic, styles, and persistence
└── README.md    # Project documentation
```

## Privacy

The application runs entirely in the browser. Test history, marked questions, mistakes, and theme preferences are stored locally on the device using `localStorage`. No account, database, or backend service is required.

## Contributing

Contributions are welcome. You can help by:

- Adding more aptitude questions
- Improving answer coverage and explanations
- Improving responsive layouts
- Adding accessibility improvements
- Fixing scoring or test-navigation issues

Before submitting a pull request:

1. Fork the repository
2. Create a focused feature branch
3. Test the changes in a current browser
4. Open a pull request with a clear description

## License

No license has been specified for this repository. Check with the repository owner before using it beyond personal or educational experimentation.

<div align="center">

**Built for focused aptitude practice**

</div>
