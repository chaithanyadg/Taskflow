# Taskflow
🚀 Overview

The Taskflow Collaborative Postman Collection provides:

A complete set of Taskflow API endpoints

Preconfigured authorization

Shared test scripts and workflows

Team-friendly environment variables

Examples for request/response usage

Automation-ready configurations for CI/CD

This enables developers, QA engineers, and DevOps teams to collaborate seamlessly while ensuring consistent API behavior across environments.

📦 Repository Structure
/
├── postman/
│   ├── Taskflow.postman_collection.json
│   ├── Taskflow_Environment.postman_environment.json
│   └── workflows/
│       ├── create-task.json
│       ├── update-task.json
│       └── run-full-flow.json
├── .github/
│   └── workflows/
│       └── postman-tests.yml
├── README.md
└── LICENSE

🛠️ Getting Started
1. Import the Collection

You can import the JSON files directly into Postman:

Open Postman

Go to File → Import

Select:

Taskflow.postman_collection.json

Taskflow_Environment.postman_environment.json

2. Set Up Environment Variables

The environment file includes:

Variable	Description
base_url	Base URL of Taskflow API
api_key	API authentication key
workspace_id	Taskflow workspace reference
task_id	Used for dynamic workflows

Update these fields with values for your environment.

▶️ Running the Collection
Manual Execution

Select the collection in Postman

Click Run Collection

Choose an environment

Execute the workflow

Automated CI Testing (GitHub Actions)

A GitHub Action workflow is included:

name: Run Postman Tests

on: [push, pull_request]

jobs:
  postman-tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3

      - name: Install Newman
        run: npm install -g newman newman-reporter-html

      - name: Run Postman Tests
        run: |
          newman run postman/Taskflow.postman_collection.json \
            -e postman/Taskflow_Environment.postman_environment.json \
            --reporters cli,html \
            --reporter-html-export reports/taskflow-report.html


This action ensures automated API test execution on every push or pull request.

🧪 Testing & Validation

The collection includes:

Request-level tests

Workflow validation scripts

Chained variable extraction

Error handling and response-time checks

All tests execute automatically via both Postman Runner and Newman.

🤝 Collaboration

To collaborate through Postman:

Share the collection using a Postman Team Workspace

Enable change history and versioning

Commit updates to GitHub for traceability

🐛 Issues & Contributions

Contributions are welcome!
If you find a bug or want to request a feature:

Open an Issue in this repo

Submit a Pull Request with a clear description

Follow commit conventions and branch naming rules

📄 License

This project is licensed under the MIT License.
Feel free to use, modify, and share.
