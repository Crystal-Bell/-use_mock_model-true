your-repo/
├── vercel.json
├── requirements.txt
└── api/
    └── agent.py
# -use_mock_model-true

https://openapi.vercel.sh/vercel.json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "functions": {
    "api/agent.py": {
      "maxDuration": 60,
      "excludeFiles": "tests/**,docs/**,*.md"
    }
  }
}

requirements.txt
fastapi>=0.115.0,<1.0.0
httpx>=0.27.0,<1.0.0

api/agent.py
​Includes deterministic pre-checks and post-checks alongside a clean placeholder call_model_api(...) function—so you can test the governance logic locally with a mock response before wiring up a real model API key.import os
from typing import Any
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI(title="M.A.D. Governance Check Agent")

GOVERNANCE_RULES = """
1. State clearly what is a documented concept/draft vs. physically tested or verified.
2. Cite only sources explicitly supplied in verified_sources; mark gaps as UNVERIFIED_GAP.
3. Never treat an unbuilt design, simulation, or unlinked file as proven hardware or legal clearance.
"""


class SourceItem(BaseModel):
    label: str = Field(..., min_length=1)
    url_or_ref: str = Field(..., min_length=1)
    stage: str = Field(default="concept-only")


class AuditRequest(BaseModel):
    query: str = Field(..., min_length=1)
    verified_sources: list[SourceItem] = Field(default_factory=list)
    use_mock_model: bool = Field(default=True)


def call_model_api(query: str, sources: list[SourceItem]) -> str:
    """
    Replace this stub with your chosen model API call using os.environ["MODEL_API_KEY"].
    Keep use_mock_model=True during initial local/smoke testing so you spend zero API quota.
    """
    api_key = os.environ.get("MODEL_API_KEY", "").strip()
    if not api_key:
        raise RuntimeError(
            "Missing MODEL_API_KEY in environment. Set it in Vercel Environment Variables "
            "or your local .env (never commit secrets to GitHub)."
        )
    # Wire your HTTP request to your chosen model provider here using `api_key`.
    source_summary = ", ".join(f"{s.label} ({s.stage})" for s in sources)
    return (
        f"Concept vs. Tested: Documented check only; not physically tested.\n"
        f"Query: {query}\n"
        f"Sources checked: {source_summary}"
    )


def run_deterministic_checks(draft: str, sources: list[SourceItem]) -> list[str]:
    failures: list[str] = []
    if not sources:
        failures.append("MISSING_VERIFIED_SOURCES: At least one source item is required.")
    if "concept vs. tested" not in draft.lower():
        failures.append("MISSING_REALITY_BOUNDARY: Output must state Concept vs. Tested status.")
    if "source:" not in draft.lower() and "sources checked:" not in draft.lower():
        failures.append("MISSING_SOURCE_TRACE: Output must list checked sources.")
    return failures


@app.post("/api/agent")
def check_claim(payload: AuditRequest) -> dict[str, Any]:
    if not payload.verified_sources:
        return {
            "status": "BLOCKED_NO_SOURCES",
            "rules_applied": GOVERNANCE_RULES.strip(),
            "failures": ["MISSING_VERIFIED_SOURCES: Provide at least one verified source first."],
            "tested_status": "untested-code-skeleton",
        }

    if payload.use_mock_model:
        source_list = ", ".join(f"{s.label} [{s.stage}]" for s in payload.verified_sources)
        draft = (
            f"Concept vs. Tested: Paper/code check only—no physical hardware test or external verification.\n"
            f"Target: {payload.query}\n"
            f"Sources Checked: {source_list}\n"
            f"Open Gaps: Confirm primary source text and physical test records before claiming performance."
        )
    else:
        try:
            draft = call_model_api(payload.query, payload.verified_sources)
        except RuntimeError as exc:
            return {
                "status": "CONFIG_ERROR",
                "failures": [str(exc)],
                "tested_status": "untested-code-skeleton",
            }

    failures = run_deterministic_checks(draft, payload.verified_sources)
    return {
        "status": "PASSED_GATES" if not failures else "FAILED_GATES",
        "failures": failures,
        "draft": draft,
        "tested_status": "untested-code-skeleton",
    }
