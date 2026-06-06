secure-api/
├── main.py                 # FastAPI app entry point
├── requirements.txt        # Dependencies
├── .env.example           # Example environment variables
├── .gitignore             # Git ignore file
├── app/
│   ├── __init__.py
│   ├── models.py          # Database models
│   ├── schemas.py         # Pydantic schemas for validation
│   ├── database.py        # Database setup
│   ├── security.py        # Security utilities (hashing, JWT)
│   └── routes/
│       ├── __init__.py
│       ├── auth.py        # Authentication endpoints
│       └── users.py       # User management endpoints
├── tests/
│   ├── __init__.py
│   └── test_auth.py       # Tests for auth
└── README.md              # Project documentation
