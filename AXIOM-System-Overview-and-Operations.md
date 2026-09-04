# AXIOM System Overview and Operations

## Project overview

AXIOM Portfolio Intelligence is an educational portfolio-research platform combining market data, adaptive portfolio optimization, financial-news sentiment, risk analytics, AI-generated explanations, saved analysis history, and benchmark comparison.

The repository is named `AI-Powered-Portfolio-Optimizer`, while AXIOM Portfolio Intelligence is the product name.

> AXIOM is intended for research, education, and portfolio demonstration. It does not provide financial advice or guarantee future performance.

## Main workflow

1. Create an account and authenticate.
2. Create or select a portfolio.
3. Add US or Indian equity holdings.
4. Fetch historical prices and ticker-relevant financial news.
5. Run constrained portfolio optimization.
6. Apply sentiment and health signals.
7. Review target weights, risk metrics, and AI explanations.
8. Save the analysis run.
9. Compare final targets with equal weight and SPY.
10. Download the portfolio report.

## Technology stack

* Python
* Streamlit
* FastAPI
* SQLite
* pandas and NumPy
* SciPy and quantitative optimization
* yfinance
* FinBERT
* FAISS
* LangChain
* Groq
* Plotly
* Docker and Docker Compose
* AWS EC2 and CloudFormation

## Authentication and authorization

New passwords are stored using bcrypt. Accounts created by an older build may contain legacy SHA-256 hashes; these are automatically upgraded to bcrypt after a successful login.

The optional FastAPI service uses bearer JWT authentication. JWT subjects are checked against current database users. Portfolio, holding, history, analysis, and benchmark operations verify that the requested portfolio belongs to the authenticated user.

Password reset using only a username and email address is disabled. A future recovery implementation must use signed, single-use, expiring tokens delivered to a verified address.

## Secret management

Local configuration is stored in an ignored `.env` file.

Required FastAPI settings include:

```env
SECRET_KEY=<random-value-of-at-least-32-characters>
CORS_ORIGINS=http://localhost:8501
```

Secrets, API keys, private keys, databases, and portfolio information must never be committed to Git.

Production deployments should use AWS Secrets Manager or Systems Manager Parameter Store with an EC2 IAM role.

## Backtesting methodology

The repository contains a leakage-aware, price-only walk-forward backtest covering 4 January 2021 through 31 December 2025.

The evaluation compares:

* quantitative optimization
* monthly equal weight
* the S&P 500 benchmark

Portfolio turnover is measured against drifted pre-trade weights:

```text
one-way turnover =
0.5 × sum(abs(target weight - drifted pre-trade weight))
```

Transaction costs apply to complete bought-and-sold notional. The first portfolio establishment is excluded from turnover and transaction costs. Gross and net NAV are recorded separately, with net performance treated as the primary result.

AI-adjusted historical performance is intentionally not claimed because the repository does not contain a point-in-time historical news and sentiment dataset.

## Verified development checks

The project currently passes:

* Python compilation
* 78 automated tests
* Git whitespace validation
* ownership-isolation regression tests
* legacy password-migration tests
* turnover-accounting tests

Run locally:

```powershell
python -m compileall -q frontend src backend scripts
python -m pytest -q
git diff --check
```

## Deployment architecture

The verified deployment uses:

```text
Browser
  → AWS security group
  → EC2
  → Docker Compose
  → Streamlit
  → SQLite and FAISS persistent volume
```

The FastAPI service is optional and is not required in the current Streamlit request path.

## Current production priorities

1. Add a stable domain and HTTPS.
2. Move secrets to AWS Secrets Manager or SSM.
3. Add CloudWatch monitoring and alarms.
4. Enable dependency and code-security scanning.
5. Add CI checks and health-gated deployment.
6. Pin and continuously test dependencies.
7. Add immutable build and model metadata.
8. Introduce PostgreSQL only when concurrency requires it.

## Important documentation

* `README.md`
* `docs/setup.md`
* `docs/architecture.md`
* `docs/api_reference.md`
* `backtesting.md`
* `deploy/aws/README.md`

The generated FastAPI OpenAPI schema at `/openapi.json` is the authoritative API contract.
