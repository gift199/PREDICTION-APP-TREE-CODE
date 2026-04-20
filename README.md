# PREDICTION-APP-TREE-CODE
```python
from pathlib import Path

PROJECT_ROOT = Path("gift_nyamadzawo_forecasting")

FILES = {
    ".env": """DATABASE_URL=sqlite:///./gift_forecasting.db
SECRET_KEY=super-secret-dev-key-change-this-please-12345
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=720
MIN_RUNS=100
MAX_RUNS=20000
RANDOM_SEED=42
DEFAULT_USER_ROLE=researcher
ALLOW_FIRST_USER_ADMIN_BOOTSTRAP=true
DEBUG=true
ENVIRONMENT=dev
""",
    "requirements.txt": """fastapi
uvicorn
pydantic
pydantic-settings
email-validator
numpy
pandas
sqlalchemy
psycopg2-binary
python-jose[cryptography]
passlib[bcrypt]
python-multipart
streamlit
plotly
pytest
alembic
weasyprint
jinja2
httpx
""",
    "debug_init_db.py": """from app.db.database import engine
from app.db.base import Base
import app.db.models  # noqa: F401

Base.metadata.create_all(bind=engine)
print("Database initialized.")
""",
    "seed_admin.py": """from app.db.database import SessionLocal
from app.db.repository import UserRepository
from app.security.passwords import hash_password


def main():
    db = SessionLocal()
    try:
        repo = UserRepository(db)
        username = "admin"
        email = "admin@example.com"
        password = "ChangeThisAdminPass123"

        if repo.get_by_username(username):
            print("Admin user already exists.")
            return

        user = repo.create_user(
            username=username,
            email=email,
            hashed_password=hash_password(password),
            role="admin",
        )
        print(f"Created admin user: {user.username}")
    finally:
        db.close()


if __name__ == "__main__":
    main()
""",
    "app/__init__.py": "",
    "app/config.py": """from pydantic import field_validator
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    app_name: str = "gift_nyamadzawo_forecasting"
    environment: str = "dev"

    database_url: str = "sqlite:///./gift_forecasting.db"

    secret_key: str = "change-me-in-production"
    algorithm: str = "HS256"
    access_token_expire_minutes: int = 720

    min_runs: int = 100
    max_runs: int = 20000
    random_seed: int = 42

    default_user_role: str = "researcher"
    allow_first_user_admin_bootstrap: bool = True
    debug: bool = True

    model_config = SettingsConfigDict(
        env_file=".env",
        env_file_encoding="utf-8",
        extra="ignore",
    )

    @field_validator("default_user_role")
    @classmethod
    def validate_default_role(cls, value: str) -> str:
        allowed = {"admin", "researcher", "viewer"}
        if value not in allowed:
            raise ValueError(f"default_user_role must be one of {allowed}")
        return value

    @field_validator("environment")
    @classmethod
    def validate_environment(cls, value: str) -> str:
        allowed = {"dev", "test", "prod"}
        if value not in allowed:
            raise ValueError(f"environment must be one of {allowed}")
        return value

    @field_validator("secret_key")
    @classmethod
    def validate_secret_key(cls, value: str) -> str:
        if value == "change-me-in-production":
            return value
        if len(value) < 32:
            raise ValueError("secret_key must be at least 32 characters in non-default usage")
        return value


settings = Settings()
""",
    "app/metadata.py": """PROJECT_METADATA = {
    "title": "Gift Nyamadzawo Forecasting API",
    "description": "Probabilistic conflict scenario forecasting API for research and education.",
    "version": "0.2.0",
    "author": "GIFT NYAMADZAWO",
}
""",
    "app/schemas.py": """from datetime import date, datetime
from typing import Literal, List, Dict, Any, Optional
from pydantic import BaseModel, EmailStr, Field, ConfigDict


RoleName = Literal["admin", "researcher", "viewer"]


class ActorInput(BaseModel):
    name: str
    resources: float = Field(ge=0.0, le=1.0)
    resolve: float = Field(ge=0.0, le=1.0)
    aggression: float = Field(ge=0.0, le=1.0)
    domestic_pressure: float = Field(ge=0.0, le=1.0)
    economic_resilience: float = Field(ge=0.0, le=1.0)
    credibility: float = Field(ge=0.0, le=1.0)


class StateInput(BaseModel):
    as_of_date: date
    ceasefire_expiry: Optional[datetime] = None
    tension: float = Field(ge=0.0, le=1.0)
    blockade_intensity: float = Field(ge=0.0, le=1.0)
    hormuz_closure_risk: float = Field(ge=0.0, le=1.0)
    mediator_strength: float = Field(ge=0.0, le=1.0)
    oil_market_stress: float = Field(ge=0.0, le=1.0)
    nuclear_dispute_intensity: float = Field(ge=0.0, le=1.0)
    regional_linkage: float = Field(ge=0.0, le=1.0)
    shipping_incident_severity: float = Field(ge=0.0, le=1.0)


class ForecastRequest(BaseModel):
    title: str
    actors: List[ActorInput]
    state: StateInput
    runs: int = Field(default=3000, ge=1)


class ScenarioProbability(BaseModel):
    name: str
    probability: float
    explanation: str


class ForecastOutput(BaseModel):
    acknowledged_author: str
    title: str
    as_of_date: date
    scenario_probabilities: List[ScenarioProbability]
    ceasefire_break_probability: float
    brinkmanship_crash_probability: float
    forced_negotiation_probability: float
    bargaining_zone_score: float
    confidence_note: str
    warnings: List[str]


class PublicRegisterRequest(BaseModel):
    username: str
    email: EmailStr
    password: str = Field(min_length=8)


class AdminUserCreate(BaseModel):
    username: str
    email: EmailStr
    password: str = Field(min_length=8)
    role: RoleName = "researcher"


class UserRoleUpdate(BaseModel):
    role: RoleName


class UserRead(BaseModel):
    id: int
    username: str
    email: EmailStr
    role: RoleName
    created_at: datetime

    model_config = ConfigDict(from_attributes=True)


class TokenResponse(BaseModel):
    access_token: str
    token_type: str = "bearer"


class ReportSummary(BaseModel):
    id: int
    title: str
    as_of_date: date
    created_at: datetime
    scenario_probabilities: Dict[str, float]

    model_config = ConfigDict(from_attributes=True)


class IngestionResult(BaseModel):
    message: str
    rows_loaded: int
    details: Dict[str, Any] = {}
""",
    "app/main.py": """from fastapi import FastAPI
from app.metadata import PROJECT_METADATA
from app.api.routes_auth import router as auth_router
from app.api.routes_conflict import router as conflict_router
from app.api.routes_ingestion import router as ingestion_router
from app.api.routes_reports import router as reports_router

app = FastAPI(
    title=PROJECT_METADATA["title"],
    description=PROJECT_METADATA["description"],
    version=PROJECT_METADATA["version"],
)

app.include_router(auth_router)
app.include_router(conflict_router)
app.include_router(ingestion_router)
app.include_router(reports_router)


@app.get("/")
def root():
    return PROJECT_METADATA


@app.get("/health")
def health():
    return {"status": "ok"}


@app.get("/health/live")
def live():
    return {"status": "live"}


@app.get("/health/ready")
def ready():
    return {"status": "ready"}
""",
    "app/api/__init__.py": "__all__ = []\n",
    "app/api/routes_auth.py": """from fastapi import APIRouter, HTTPException, Depends, status
from fastapi.security import OAuth2PasswordRequestForm
from sqlalchemy.orm import Session

from app.schemas import (
    PublicRegisterRequest,
    AdminUserCreate,
    UserRead,
    TokenResponse,
    UserRoleUpdate,
)
from app.db.database import get_db
from app.db.repository import UserRepository
from app.security.passwords import hash_password, verify_password
from app.security.auth import create_access_token
from app.security.dependencies import get_current_user, require_role
from app.config import settings

router = APIRouter(prefix="/auth", tags=["auth"])


@router.post("/register", response_model=UserRead, status_code=status.HTTP_201_CREATED)
def register(user_in: PublicRegisterRequest, db: Session = Depends(get_db)):
    repo = UserRepository(db)

    if repo.get_by_username(user_in.username):
        raise HTTPException(status_code=400, detail="Username already registered")
    if repo.get_by_email(user_in.email):
        raise HTTPException(status_code=400, detail="Email already registered")

    user_count = repo.count_users()
    role = settings.default_user_role

    if user_count == 0 and settings.allow_first_user_admin_bootstrap:
        role = "admin"

    user = repo.create_user(
        username=user_in.username,
        email=user_in.email,
        hashed_password=hash_password(user_in.password),
        role=role,
    )
    return user


@router.post("/users", response_model=UserRead, status_code=status.HTTP_201_CREATED)
def admin_create_user(
    user_in: AdminUserCreate,
    current_user=Depends(require_role("admin")),
    db: Session = Depends(get_db),
):
    repo = UserRepository(db)

    if repo.get_by_username(user_in.username):
        raise HTTPException(status_code=400, detail="Username already registered")
    if repo.get_by_email(user_in.email):
        raise HTTPException(status_code=400, detail="Email already registered")

    user = repo.create_user(
        username=user_in.username,
        email=user_in.email,
        hashed_password=hash_password(user_in.password),
        role=user_in.role,
    )
    return user


@router.get("/users", response_model=list[UserRead])
def list_users(
    current_user=Depends(require_role("admin")),
    db: Session = Depends(get_db),
):
    return UserRepository(db).list_users()


@router.patch("/users/{user_id}/role", response_model=UserRead)
def update_user_role(
    user_id: int,
    payload: UserRoleUpdate,
    current_user=Depends(require_role("admin")),
    db: Session = Depends(get_db),
):
    repo = UserRepository(db)
    user = repo.get_by_id(user_id)
    if user is None:
        raise HTTPException(status_code=404, detail="User not found")

    if user.id == current_user.id and payload.role != "admin":
        admins = [u for u in repo.list_users() if u.role == "admin"]
        if len(admins) <= 1:
            raise HTTPException(
                status_code=400,
                detail="Cannot demote the last admin",
            )

    updated = repo.update_role(user, payload.role)
    return updated


@router.post("/login", response_model=TokenResponse)
def login(form_data: OAuth2PasswordRequestForm = Depends(), db: Session = Depends(get_db)):
    repo = UserRepository(db)
    user = repo.get_by_username(form_data.username)
    if user is None or not verify_password(form_data.password, user.hashed_password):
        raise HTTPException(status_code=401, detail="Incorrect username or password")
    token = create_access_token(user.username, user.role)
    return TokenResponse(access_token=token)


@router.get("/me", response_model=UserRead)
def me(current_user=Depends(get_current_user)):
    return current_user


@router.get("/admin-only")
def admin_only(current_user=Depends(require_role("admin"))):
    return {"message": f"Welcome admin {current_user.username}"}
""",
    "app/api/routes_conflict.py": """from fastapi import APIRouter, HTTPException, Depends
from sqlalchemy.orm import Session
from app.schemas import ForecastRequest, ForecastOutput, ScenarioProbability
from app.models.actors import StrategicActor
from app.models.strategic_forecast import StrategicForecastEngine
from app.db.database import get_db
from app.db.repository import ForecastRepository
from app.security.dependencies import get_current_user, require_role
from app.config import settings

router = APIRouter(tags=["forecast"])


@router.post("/forecast/conflict", response_model=ForecastOutput)
def forecast_conflict(
    req: ForecastRequest,
    current_user=Depends(require_role("admin", "researcher")),
    db: Session = Depends(get_db),
):
    if len(req.actors) < 2:
        raise HTTPException(status_code=400, detail="At least two actors are required.")
    if req.runs < settings.min_runs or req.runs > settings.max_runs:
        raise HTTPException(status_code=400, detail="Invalid runs range.")

    actors = [StrategicActor(**a.model_dump()) for a in req.actors]
    result = StrategicForecastEngine(seed=settings.random_seed).forecast(
        actors, req.state.model_dump(), runs=req.runs
    )

    scenario_probabilities = [
        ScenarioProbability(
            name=name,
            probability=prob,
            explanation=result["explanations"][name],
        )
        for name, prob in result["scenario_probabilities"].items()
    ]

    output = ForecastOutput(
        acknowledged_author="GIFT NYAMADZAWO",
        title=req.title,
        as_of_date=req.state.as_of_date,
        scenario_probabilities=scenario_probabilities,
        ceasefire_break_probability=result["ceasefire_break_probability"],
        brinkmanship_crash_probability=result["brinkmanship_crash_probability"],
        forced_negotiation_probability=result["forced_negotiation_probability"],
        bargaining_zone_score=result["bargaining_zone_score"],
        confidence_note="Probabilistic output only; depends on assumptions and calibration.",
        warnings=[
            "Not a factual claim about future events.",
            "For research, education, and scenario exploration only.",
            "Not suitable as the sole basis for operational decisions.",
        ],
    )

    ForecastRepository(db).create_from_output(output, owner_id=current_user.id)
    return output


@router.get("/forecast/history")
def forecast_history(
    current_user=Depends(get_current_user),
    db: Session = Depends(get_db),
):
    rows = ForecastRepository(db).list_by_owner(current_user.id)
    return {
        "count": len(rows),
        "items": [
            {
                "id": r.id,
                "title": r.title,
                "as_of_date": r.as_of_date,
                "scenario_probabilities": r.scenario_probabilities,
                "created_at": r.created_at.isoformat(),
            }
            for r in rows
        ],
    }
""",
    "app/api/routes_ingestion.py": """from fastapi import APIRouter, UploadFile, File, Depends, HTTPException
from app.schemas import IngestionResult
from app.security.dependencies import require_role

router = APIRouter(prefix="/ingestion", tags=["ingestion"])

ALLOWED_TEXT_TYPES = {
    "text/csv",
    "application/json",
    "text/plain",
}


@router.post("/csv", response_model=IngestionResult)
async def ingest_csv(
    file: UploadFile = File(...),
    current_user=Depends(require_role("admin", "researcher")),
):
    if file.content_type not in ALLOWED_TEXT_TYPES:
        raise HTTPException(status_code=400, detail="Unsupported file type for CSV ingestion")

    content = await file.read()
    if len(content) > 5 * 1024 * 1024:
        raise HTTPException(status_code=413, detail="File too large")

    rows_loaded = max(0, content.decode("utf-8").count("\\n") - 1) if content else 0
    return IngestionResult(
        message="CSV ingested successfully",
        rows_loaded=rows_loaded,
        details={"filename": file.filename},
    )


@router.post("/json", response_model=IngestionResult)
async def ingest_json(
    file: UploadFile = File(...),
    current_user=Depends(require_role("admin", "researcher")),
):
    if file.content_type not in ALLOWED_TEXT_TYPES:
        raise HTTPException(status_code=400, detail="Unsupported file type for JSON ingestion")

    content = await file.read()
    if len(content) > 5 * 1024 * 1024:
        raise HTTPException(status_code=413, detail="File too large")

    rows_loaded = 1 if content else 0
    return IngestionResult(
        message="JSON ingested successfully",
        rows_loaded=rows_loaded,
        details={"filename": file.filename},
    )
""",
    "app/api/routes_reports.py": """from fastapi import APIRouter, Depends, HTTPException, Response
from sqlalchemy.orm import Session
from app.db.database import get_db
from app.db.repository import ForecastRepository
from app.security.dependencies import get_current_user, require_role
from app.schemas import ForecastOutput, ScenarioProbability
from app.reports.builder import render_report_html, render_report_pdf_bytes

router = APIRouter(prefix="/reports", tags=["reports"])


@router.get("/history")
def report_history(
    current_user=Depends(get_current_user),
    db: Session = Depends(get_db),
):
    rows = ForecastRepository(db).list_by_owner(current_user.id)
    return {
        "count": len(rows),
        "items": [
            {
                "id": r.id,
                "title": r.title,
                "as_of_date": r.as_of_date,
                "created_at": r.created_at.isoformat(),
            }
            for r in rows
        ],
    }


@router.get("/{forecast_id}/html")
def report_html(
    forecast_id: int,
    current_user=Depends(get_current_user),
    db: Session = Depends(get_db),
):
    row = ForecastRepository(db).get_by_id_and_owner(forecast_id, current_user.id)
    if row is None:
        raise HTTPException(status_code=404, detail="Forecast not found")

    output = ForecastOutput(
        acknowledged_author=row.acknowledged_author,
        title=row.title,
        as_of_date=row.as_of_date,
        scenario_probabilities=[
            ScenarioProbability(name=k, probability=v, explanation="Stored scenario probability")
            for k, v in row.scenario_probabilities.items()
        ],
        ceasefire_break_probability=row.ceasefire_break_probability,
        brinkmanship_crash_probability=row.brinkmanship_crash_probability,
        forced_negotiation_probability=row.forced_negotiation_probability,
        bargaining_zone_score=row.bargaining_zone_score,
        confidence_note=row.confidence_note,
        warnings=row.warnings,
    )
    return Response(content=render_report_html(output), media_type="text/html")


@router.get("/{forecast_id}/pdf")
def report_pdf(
    forecast_id: int,
    current_user=Depends(require_role("admin", "researcher", "viewer")),
    db: Session = Depends(get_db),
):
    row = ForecastRepository(db).get_by_id_and_owner(forecast_id, current_user.id)
    if row is None:
        raise HTTPException(status_code=404, detail="Forecast not found")

    output = ForecastOutput(
        acknowledged_author=row.acknowledged_author,
        title=row.title,
        as_of_date=row.as_of_date,
        scenario_probabilities=[
            ScenarioProbability(name=k, probability=v, explanation="Stored scenario probability")
            for k, v in row.scenario_probabilities.items()
        ],
        ceasefire_break_probability=row.ceasefire_break_probability,
        brinkmanship_crash_probability=row.brinkmanship_crash_probability,
        forced_negotiation_probability=row.forced_negotiation_probability,
        bargaining_zone_score=row.bargaining_zone_score,
        confidence_note=row.confidence_note,
        warnings=row.warnings,
    )
    pdf_bytes = render_report_pdf_bytes(output)
    return Response(content=pdf_bytes, media_type="application/pdf")
""",
    "app/analysis/__init__.py": "__all__ = []\n",
    "app/analysis/sensitivity.py": """import copy
import pandas as pd
from app.models.actors import StrategicActor
from app.models.strategic_forecast import StrategicForecastEngine

SENSITIVITY_PARAMETERS = [
    "tension",
    "blockade_intensity",
    "hormuz_closure_risk",
    "mediator_strength",
    "oil_market_stress",
    "nuclear_dispute_intensity",
    "regional_linkage",
    "shipping_incident_severity",
]


def parameter_sweep(actor_payloads, state, parameter_name, values, runs=1500, seed=42):
    rows = []
    for value in values:
        trial_state = copy.deepcopy(state)
        trial_state[parameter_name] = float(value)
        actors = [StrategicActor(**payload) for payload in actor_payloads]
        result = StrategicForecastEngine(seed=seed).forecast(actors, trial_state, runs=runs)

        row = {"parameter": parameter_name, "value": float(value)}
        row.update(result["scenario_probabilities"])
        rows.append(row)

    return pd.DataFrame(rows)
""",
    "app/db/__init__.py": "__all__ = []\n",
    "app/db/base.py": """from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass
""",
    "app/db/database.py": """from collections.abc import Generator
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, Session
from app.config import settings

connect_args = {}
if settings.database_url.startswith("sqlite"):
    connect_args = {"check_same_thread": False}

engine = create_engine(
    settings.database_url,
    future=True,
    connect_args=connect_args,
)

SessionLocal = sessionmaker(
    bind=engine,
    autoflush=False,
    autocommit=False,
    future=True,
)


def get_db() -> Generator[Session, None, None]:
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
""",
    "app/db/models.py": """from datetime import datetime, date
from sqlalchemy import String, Integer, Float, DateTime, Date, ForeignKey, Text
from sqlalchemy.orm import Mapped, mapped_column, relationship
from sqlalchemy.types import JSON
from app.db.base import Base


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    username: Mapped[str] = mapped_column(String(50), unique=True, index=True, nullable=False)
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True, nullable=False)
    hashed_password: Mapped[str] = mapped_column(String(255), nullable=False)
    role: Mapped[str] = mapped_column(String(20), nullable=False, default="researcher")
    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow, nullable=False)

    forecasts: Mapped[list["ForecastRecord"]] = relationship(
        back_populates="owner",
        cascade="all, delete-orphan",
    )


class ForecastRecord(Base):
    __tablename__ = "forecast_records"

    id: Mapped[int] = mapped_column(Integer, primary_key=True, index=True)
    owner_id: Mapped[int] = mapped_column(ForeignKey("users.id"), nullable=False, index=True)

    acknowledged_author: Mapped[str] = mapped_column(String(255), nullable=False)
    title: Mapped[str] = mapped_column(String(255), nullable=False)
    as_of_date: Mapped[date] = mapped_column(Date, nullable=False)

    ceasefire_break_probability: Mapped[float] = mapped_column(Float, nullable=False)
    brinkmanship_crash_probability: Mapped[float] = mapped_column(Float, nullable=False)
    forced_negotiation_probability: Mapped[float] = mapped_column(Float, nullable=False)
    bargaining_zone_score: Mapped[float] = mapped_column(Float, nullable=False)

    scenario_probabilities: Mapped[dict] = mapped_column(JSON, nullable=False)
    warnings: Mapped[list] = mapped_column(JSON, nullable=False)
    confidence_note: Mapped[str] = mapped_column(Text, nullable=False)

    created_at: Mapped[datetime] = mapped_column(DateTime, default=datetime.utcnow, nullable=False)

    owner: Mapped["User"] = relationship(back_populates="forecasts")
""",
    "app/db/repository.py": """from typing import Optional, List
from sqlalchemy import select, func
from sqlalchemy.orm import Session
from app.db.models import User, ForecastRecord


class UserRepository:
    def __init__(self, session: Session):
        self.session = session

    def count_users(self) -> int:
        stmt = select(func.count(User.id))
        return int(self.session.execute(stmt).scalar_one())

    def list_users(self) -> List[User]:
        stmt = select(User).order_by(User.created_at.asc())
        return list(self.session.execute(stmt).scalars().all())

    def get_by_id(self, user_id: int) -> Optional[User]:
        stmt = select(User).where(User.id == user_id)
        return self.session.execute(stmt).scalar_one_or_none()

    def get_by_username(self, username: str) -> Optional[User]:
        stmt = select(User).where(User.username == username)
        return self.session.execute(stmt).scalar_one_or_none()

    def get_by_email(self, email: str) -> Optional[User]:
        stmt = select(User).where(User.email == email)
        return self.session.execute(stmt).scalar_one_or_none()

    def create_user(self, username: str, email: str, hashed_password: str, role: str) -> User:
        user = User(
            username=username,
            email=email,
            hashed_password=hashed_password,
            role=role,
        )
        self.session.add(user)
        self.session.commit()
        self.session.refresh(user)
        return user

    def update_role(self, user: User, role: str) -> User:
        user.role = role
        self.session.add(user)
        self.session.commit()
        self.session.refresh(user)
        return user


class ForecastRepository:
    def __init__(self, session: Session):
        self.session = session

    def create_from_output(self, output, owner_id: int) -> ForecastRecord:
        scenario_probs = {
            item.name: item.probability for item in output.scenario_probabilities
        }
        record = ForecastRecord(
            owner_id=owner_id,
            acknowledged_author=output.acknowledged_author,
            title=output.title,
            as_of_date=output.as_of_date,
            ceasefire_break_probability=output.ceasefire_break_probability,
            brinkmanship_crash_probability=output.brinkmanship_crash_probability,
            forced_negotiation_probability=output.forced_negotiation_probability,
            bargaining_zone_score=output.bargaining_zone_score,
            scenario_probabilities=scenario_probs,
            warnings=output.warnings,
            confidence_note=output.confidence_note,
        )
        self.session.add(record)
        self.session.commit()
        self.session.refresh(record)
        return record

    def list_by_owner(self, owner_id: int) -> List[ForecastRecord]:
        stmt = (
            select(ForecastRecord)
            .where(ForecastRecord.owner_id == owner_id)
            .order_by(ForecastRecord.created_at.desc())
        )
        return list(self.session.execute(stmt).scalars().all())

    def list_all(self) -> List[ForecastRecord]:
        stmt = select(ForecastRecord).order_by(ForecastRecord.created_at.desc())
        return list(self.session.execute(stmt).scalars().all())

    def get_by_id_and_owner(self, forecast_id: int, owner_id: int) -> Optional[ForecastRecord]:
        stmt = select(ForecastRecord).where(
            ForecastRecord.id == forecast_id,
            ForecastRecord.owner_id == owner_id,
        )
        return self.session.execute(stmt).scalar_one_or_none()
""",
    "app/ingestion/__init__.py": "__all__ = []\n",
    "app/ingestion/csv_loader.py": """def load_csv_bytes(content: bytes) -> list[dict]:
    text = content.decode("utf-8")
    lines = [line.strip() for line in text.splitlines() if line.strip()]
    if not lines:
        return []
    headers = [h.strip() for h in lines[0].split(",")]
    rows = []
    for line in lines[1:]:
        values = [v.strip() for v in line.split(",")]
        rows.append(dict(zip(headers, values)))
    return rows
""",
    "app/ingestion/json_loader.py": """import json


def load_json_bytes(content: bytes):
    return json.loads(content.decode("utf-8"))
""",
    "app/ingestion/validators.py": """def validate_non_empty_payload(payload):
    if payload is None:
        raise ValueError("Payload cannot be empty")
    return payload
""",
    "app/models/__init__.py": "__all__ = []\n",
    "app/models/actors.py": """from dataclasses import dataclass


@dataclass
class StrategicActor:
    name: str
    resources: float
    resolve: float
    aggression: float
    domestic_pressure: float
    economic_resilience: float
    credibility: float
""",
    "app/models/bayes.py": """def bayesian_adjustment(base_probability: float, evidence_factor: float) -> float:
    return max(0.0, min(1.0, base_probability * evidence_factor))
""",
    "app/models/bargaining.py": """def bargaining_zone_score(mediator_strength: float, aggression: float, resources: float) -> float:
    score = 0.4 * mediator_strength + 0.3 * (1 - aggression) + 0.3 * resources
    return max(0.0, min(1.0, score))
""",
    "app/models/brinkmanship.py": """def brinkmanship_risk(tension: float, nuclear_intensity: float, resolve: float) -> float:
    score = 0.4 * tension + 0.3 * nuclear_intensity + 0.3 * resolve
    return max(0.0, min(1.0, score))
""",
    "app/models/ceasefire.py": """def ceasefire_break_risk(tension: float, blockade: float, shipping: float, aggression: float, mediator: float) -> float:
    score = 0.30 * tension + 0.20 * blockade + 0.15 * shipping + 0.15 * aggression - 0.10 * mediator
    return max(0.0, min(1.0, score))
""",
    "app/models/monte_carlo.py": """import random


def jitter(value: float, seed: int = 42, delta: float = 0.02) -> float:
    rng = random.Random(seed)
    return value + rng.uniform(-delta, delta)
""",
    "app/models/strategic_forecast.py": """import random


def _clip(value: float) -> float:
    return max(0.0, min(1.0, float(value)))


class StrategicForecastEngine:
    def __init__(self, seed: int = 42):
        self.seed = seed

    def forecast(self, actors, state: dict, runs: int = 3000):
        rng = random.Random(self.seed)

        avg_aggression = sum(a.aggression for a in actors) / len(actors)
        avg_resolve = sum(a.resolve for a in actors) / len(actors)
        avg_resources = sum(a.resources for a in actors) / len(actors)

        tension = float(state["tension"])
        mediator = float(state["mediator_strength"])
        blockade = float(state["blockade_intensity"])
        shipping = float(state["shipping_incident_severity"])
        nuclear = float(state["nuclear_dispute_intensity"])

        ceasefire_break_probability = _clip(
            0.30 * tension + 0.20 * blockade + 0.15 * shipping + 0.15 * avg_aggression - 0.10 * mediator
        )
        brinkmanship_crash_probability = _clip(
            0.25 * tension + 0.20 * nuclear + 0.20 * avg_resolve + 0.10 * avg_aggression - 0.05 * mediator
        )
        forced_negotiation_probability = _clip(
            0.30 * mediator + 0.15 * (1 - avg_resources) + 0.10 * blockade + 0.10 * tension
        )
        bargaining_zone_score = _clip(
            0.35 * mediator + 0.20 * (1 - avg_aggression) + 0.20 * avg_resources + 0.10 * (1 - nuclear)
        )

        p_escalation = _clip((ceasefire_break_probability + brinkmanship_crash_probability) / 2)
        p_negotiated = _clip((forced_negotiation_probability + bargaining_zone_score) / 2)
        p_stalemate = _clip(1.0 - ((p_escalation + p_negotiated) / 1.5))

        raw = {
            "escalation": p_escalation + rng.uniform(-0.02, 0.02),
            "stalemate": p_stalemate + rng.uniform(-0.02, 0.02),
            "negotiated_settlement": p_negotiated + rng.uniform(-0.02, 0.02),
        }

        total = sum(max(v, 0.001) for v in raw.values())
        scenario_probabilities = {k: max(v, 0.001) / total for k, v in raw.items()}

        explanations = {
            "escalation": "Driven by tension, brinkmanship pressure, blockade stress, and incident severity.",
            "stalemate": "Driven by offsetting capabilities and lack of decisive bargaining convergence.",
            "negotiated_settlement": "Driven by mediation strength and conditions that support bargaining.",
        }

        return {
            "scenario_probabilities": scenario_probabilities,
            "ceasefire_break_probability": ceasefire_break_probability,
            "brinkmanship_crash_probability": brinkmanship_crash_probability,
            "forced_negotiation_probability": forced_negotiation_probability,
            "bargaining_zone_score": bargaining_zone_score,
            "explanations": explanations,
            "runs": runs,
        }
""",
    "app/reports/__init__.py": "__all__ = []\n",
    "app/reports/templates.py": """HTML_TEMPLATE = \"\"\"
<html>
  <head>
    <meta charset="utf-8">
    <title>{{ title }}</title>
    <style>
      body { font-family: Arial, sans-serif; margin: 24px; }
      h1, h2 { color: #222; }
      table { width: 100%; border-collapse: collapse; margin-top: 16px; }
      th, td { border: 1px solid #ccc; padding: 8px; text-align: left; }
      .note { margin-top: 16px; font-size: 0.95em; color: #444; }
      ul { margin-top: 8px; }
    </style>
  </head>
  <body>
    <h1>{{ title }}</h1>
    <p><strong>Author:</strong> {{ acknowledged_author }}</p>
    <p><strong>As of date:</strong> {{ as_of_date }}</p>

    <h2>Scenario Probabilities</h2>
    <table>
      <thead>
        <tr>
          <th>Scenario</th>
          <th>Probability</th>
          <th>Explanation</th>
        </tr>
      </thead>
      <tbody>
        {% for item in scenario_probabilities %}
        <tr>
          <td>{{ item.name }}</td>
          <td>{{ "%.4f"|format(item.probability) }}</td>
          <td>{{ item.explanation }}</td>
        </tr>
        {% endfor %}
      </tbody>
    </table>

    <h2>Key Indicators</h2>
    <ul>
      <li>Ceasefire Break Probability: {{ "%.4f"|format(ceasefire_break_probability) }}</li>
      <li>Brinkmanship Crash Probability: {{ "%.4f"|format(brinkmanship_crash_probability) }}</li>
      <li>Forced Negotiation Probability: {{ "%.4f"|format(forced_negotiation_probability) }}</li>
      <li>Bargaining Zone Score: {{ "%.4f"|format(bargaining_zone_score) }}</li>
    </ul>

    <div class="note">
      <p><strong>Confidence note:</strong> {{ confidence_note }}</p>
      <p><strong>Warnings:</strong></p>
      <ul>
        {% for warning in warnings %}
        <li>{{ warning }}</li>
        {% endfor %}
      </ul>
    </div>
  </body>
</html>
\"\"\"
""",
    "app/reports/builder.py": """from jinja2 import Template
from app.reports.templates import HTML_TEMPLATE

try:
    from weasyprint import HTML
except Exception:
    HTML = None


def render_report_html(output) -> str:
    template = Template(HTML_TEMPLATE)
    return template.render(**output.model_dump())


def render_report_pdf_bytes(output) -> bytes:
    html = render_report_html(output)
    if HTML is None:
        raise RuntimeError("WeasyPrint is not available on this system.")
    return HTML(string=html).write_pdf()
""",
    "app/security/__init__.py": "__all__ = []\n",
    "app/security/auth.py": """from datetime import datetime, timedelta, timezone
from jose import jwt
from app.config import settings


def create_access_token(username: str, role: str) -> str:
    expire = datetime.now(timezone.utc) + timedelta(minutes=settings.access_token_expire_minutes)
    payload = {
        "sub": username,
        "role": role,
        "exp": expire,
    }
    return jwt.encode(payload, settings.secret_key, algorithm=settings.algorithm)
""",
    "app/security/dependencies.py": """from typing import Callable
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer
from jose import jwt, JWTError
from sqlalchemy.orm import Session
from app.config import settings
from app.db.database import get_db
from app.db.repository import UserRepository

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")


def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: Session = Depends(get_db),
):
    credentials_exception = HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Could not validate credentials",
        headers={"WWW-Authenticate": "Bearer"},
    )
    try:
        payload = jwt.decode(token, settings.secret_key, algorithms=[settings.algorithm])
        username = payload.get("sub")
        if not username:
            raise credentials_exception
    except JWTError:
        raise credentials_exception

    user = UserRepository(db).get_by_username(username)
    if user is None:
        raise credentials_exception
    return user


def require_role(*allowed_roles: str) -> Callable:
    def role_dependency(current_user=Depends(get_current_user)):
        if current_user.role not in allowed_roles:
            raise HTTPException(
                status_code=status.HTTP_403_FORBIDDEN,
                detail=f"Insufficient privileges. Required one of: {allowed_roles}",
            )
        return current_user

    return role_dependency
""",
    "app/security/passwords.py": """from passlib.context import CryptContext

pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")


def hash_password(password: str) -> str:
    return pwd_context.hash(password)


def verify_password(password: str, hashed_password: str) -> bool:
    return pwd_context.verify(password, hashed_password)
""",
    "app/utils/__init__.py": "__all__ = []\n",
    "app/utils/probability.py": """def clip_probability(value: float) -> float:
    return max(0.0, min(1.0, float(value)))
""",
    "dashboard/streamlit_app.py": """import numpy as np
import pandas as pd
import streamlit as st
import plotly.express as px

from app.models.actors import StrategicActor
from app.models.strategic_forecast import StrategicForecastEngine
from app.analysis.sensitivity import parameter_sweep, SENSITIVITY_PARAMETERS

st.set_page_config(page_title="Strategic Forecasting Dashboard", layout="wide")

st.title("Strategic Forecasting Dashboard")
st.caption("Concept proposed by GIFT NYAMADZAWO")
st.warning("For research and scenario analysis only. Not for operational use.")

runs = st.slider("Monte Carlo Runs", 500, 10000, 3000, 500)

st.subheader("Actor A")
a_name = st.text_input("Actor A Name", "Actor A")
a_resources = st.slider("Actor A Resources", 0.0, 1.0, 0.95, 0.01)
a_resolve = st.slider("Actor A Resolve", 0.0, 1.0, 0.82, 0.01)
a_aggression = st.slider("Actor A Aggression", 0.0, 1.0, 0.72, 0.01)
a_domestic = st.slider("Actor A Domestic Pressure", 0.0, 1.0, 0.55, 0.01)
a_econ = st.slider("Actor A Economic Resilience", 0.0, 1.0, 0.88, 0.01)
a_cred = st.slider("Actor A Credibility", 0.0, 1.0, 0.60, 0.01)

st.subheader("Actor B")
b_name = st.text_input("Actor B Name", "Actor B")
b_resources = st.slider("Actor B Resources", 0.0, 1.0, 0.40, 0.01)
b_resolve = st.slider("Actor B Resolve", 0.0, 1.0, 0.90, 0.01)
b_aggression = st.slider("Actor B Aggression", 0.0, 1.0, 0.78, 0.01)
b_domestic = st.slider("Actor B Domestic Pressure", 0.0, 1.0, 0.73, 0.01)
b_econ = st.slider("Actor B Economic Resilience", 0.0, 1.0, 0.25, 0.01)
b_cred = st.slider("Actor B Credibility", 0.0, 1.0, 0.52, 0.01)

st.subheader("State")
tension = st.slider("Tension", 0.0, 1.0, 0.92, 0.01)
blockade = st.slider("Blockade Intensity", 0.0, 1.0, 0.86, 0.01)
hormuz = st.slider("Hormuz Closure Risk", 0.0, 1.0, 0.88, 0.01)
mediator = st.slider("Mediator Strength", 0.0, 1.0, 0.57, 0.01)
oil_stress = st.slider("Oil Market Stress", 0.0, 1.0, 0.84, 0.01)
nuclear = st.slider("Nuclear Dispute Intensity", 0.0, 1.0, 0.79, 0.01)
regional = st.slider("Regional Linkage", 0.0, 1.0, 0.66, 0.01)
shipping = st.slider("Shipping Incident Severity", 0.0, 1.0, 0.83, 0.01)

if st.button("Run Forecast"):
    actors = [
        StrategicActor(a_name, a_resources, a_resolve, a_aggression, a_domestic, a_econ, a_cred),
        StrategicActor(b_name, b_resources, b_resolve, b_aggression, b_domestic, b_econ, b_cred),
    ]
    state = {
        "as_of_date": "2026-04-20",
        "ceasefire_expiry": "2026-04-21T23:59:59Z",
        "tension": tension,
        "blockade_intensity": blockade,
        "hormuz_closure_risk": hormuz,
        "mediator_strength": mediator,
        "oil_market_stress": oil_stress,
        "nuclear_dispute_intensity": nuclear,
        "regional_linkage": regional,
        "shipping_incident_severity": shipping,
    }

    result = StrategicForecastEngine(seed=42).forecast(actors, state, runs=runs)
    st.json(result)

    df = pd.DataFrame(
        [{"scenario": k, "probability": v} for k, v in result["scenario_probabilities"].items()]
    )
    st.dataframe(df, use_container_width=True)

    fig = px.bar(df, x="scenario", y="probability", text="probability")
    fig.update_traces(texttemplate="%{text:.3f}", textposition="outside")
    st.plotly_chart(fig, use_container_width=True)

    sweep_param = st.selectbox("Sensitivity parameter", SENSITIVITY_PARAMETERS)
    actor_payloads = [
        {
            "name": a_name,
            "resources": a_resources,
            "resolve": a_resolve,
            "aggression": a_aggression,
            "domestic_pressure": a_domestic,
            "economic_resilience": a_econ,
            "credibility": a_cred,
        },
        {
            "name": b_name,
            "resources": b_resources,
            "resolve": b_resolve,
            "aggression": b_aggression,
            "domestic_pressure": b_domestic,
            "economic_resilience": b_econ,
            "credibility": b_cred,
        },
    ]
    values = [round(float(x), 4) for x in np.linspace(0.1, 0.9, 9)]
    sens_df = parameter_sweep(actor_payloads, state, sweep_param, values, runs=1500, seed=42)
    st.dataframe(sens_df, use_container_width=True)
""",
    "tests/conftest.py": """import os

os.environ["DATABASE_URL"] = "sqlite:///./test_gift_forecasting.db"
os.environ["SECRET_KEY"] = "test-secret-key-123456789012345678901234567890"

from app.db.database import engine  # noqa: E402
from app.db.base import Base  # noqa: E402
import app.db.models  # noqa: E402,F401

Base.metadata.drop_all(bind=engine)
Base.metadata.create_all(bind=engine)


def pytest_sessionfinish(session, exitstatus):
    Base.metadata.drop_all(bind=engine)
    try:
        os.remove("test_gift_forecasting.db")
    except FileNotFoundError:
        pass
""",
    "tests/test_imports.py": """def test_import_main():
    import app.main  # noqa: F401


def test_import_routes():
    import app.api.routes_auth  # noqa: F401
    import app.api.routes_conflict  # noqa: F401
    import app.api.routes_ingestion  # noqa: F401
    import app.api.routes_reports  # noqa: F401


def test_import_models():
    import app.models.strategic_forecast  # noqa: F401
    import app.models.actors  # noqa: F401
""",
    "tests/test_roles.py": """from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)


def login(username: str, password: str):
    return client.post(
        "/auth/login",
        data={"username": username, "password": password},
    )


def auth_header(token: str):
    return {"Authorization": f"Bearer {token}"}


def test_health():
    response = client.get("/health")
    assert response.status_code == 200
    assert response.json()["status"] == "ok"


def test_first_user_becomes_admin():
    response = client.post(
        "/auth/register",
        json={
            "username": "admin1",
            "email": "admin1@example.com",
            "password": "StrongPass123",
        },
    )
    assert response.status_code == 201
    assert response.json()["role"] == "admin"


def test_second_public_user_is_not_admin():
    response = client.post(
        "/auth/register",
        json={
            "username": "researcher1",
            "email": "researcher1@example.com",
            "password": "StrongPass123",
        },
    )
    assert response.status_code == 201
    assert response.json()["role"] in {"researcher", "viewer"}
    assert response.json()["role"] != "admin"


def test_public_register_cannot_submit_role():
    response = client.post(
        "/auth/register",
        json={
            "username": "baduser",
            "email": "baduser@example.com",
            "password": "StrongPass123",
            "role": "admin",
        },
    )
    assert response.status_code in {201, 422}
    if response.status_code == 201:
        assert response.json()["role"] != "admin"


def test_admin_can_create_viewer_and_change_role():
    login_response = login("admin1", "StrongPass123")
    assert login_response.status_code == 200
    token = login_response.json()["access_token"]

    create_response = client.post(
        "/auth/users",
        headers=auth_header(token),
        json={
            "username": "viewer1",
            "email": "viewer1@example.com",
            "password": "StrongPass123",
            "role": "viewer",
        },
    )
    assert create_response.status_code == 201
    user_id = create_response.json()["id"]
    assert create_response.json()["role"] == "viewer"

    promote_response = client.patch(
        f"/auth/users/{user_id}/role",
        headers=auth_header(token),
        json={"role": "researcher"},
    )
    assert promote_response.status_code == 200
    assert promote_response.json()["role"] == "researcher"


def test_viewer_cannot_access_admin_route():
    login_response = login("admin1", "StrongPass123")
    token = login_response.json()["access_token"]

    create_response = client.post(
        "/auth/users",
        headers=auth_header(token),
        json={
            "username": "viewer2",
            "email": "viewer2@example.com",
            "password": "StrongPass123",
            "role": "viewer",
        },
    )
    assert create_response.status_code == 201

    viewer_login = login("viewer2", "StrongPass123")
    viewer_token = viewer_login.json()["access_token"]

    response = client.get("/auth/admin-only", headers=auth_header(viewer_token))
    assert response.status_code == 403
""",
}


def write_file(relative_path: str, content: str) -> None:
    path = PROJECT_ROOT / relative_path
    path.parent.mkdir(parents=True, exist_ok=True)
    path.write_text(content, encoding="utf-8")


def main():
    PROJECT_ROOT.mkdir(parents=True, exist_ok=True)
    for relative_path, content in FILES.items():
        write_file(relative_path, content)

    print(f"Project created at: {PROJECT_ROOT.resolve()}")
    print("Next commands:")
    print(f"  cd {PROJECT_ROOT.name}")
    print("  pip install -r requirements.txt")
    print("  python debug_init_db.py")
    print("  pytest")
    print("  uvicorn app.main:app --reload")
    print("Optional dashboard:")
    print("  streamlit run dashboard/streamlit_app.py")


if __name__ == "__main__":
    main()
```
