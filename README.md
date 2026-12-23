# End-to-End Visa Prediction Project

An end-to-end machine learning project for classifying US visa applications as **Certified** or **Denied**. The repository includes the EasyVisa dataset, exploratory analysis notebooks, the planned modular ML source layout, configuration areas, Docker support, DVC metadata, and a CI/CD workflow scaffold.

**Repository:** https://github.com/alhasanmolla/End-to-End-Machine-Learning-Project-Implementation

**License:** MIT
**Dataset source:** [EasyVisa Dataset on Kaggle](https://www.kaggle.com/datasets/moro23/easyvisa-dataset)

> **Current project status:** The dataset and exploratory notebooks are available, and the production package structure has been created. Several implementation files and configuration files are currently scaffolds and have not yet been populated.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Repository Structure](#repository-structure)
- [ML Pipeline Design](#ml-pipeline-design)
- [Prerequisites](#prerequisites)
- [Local Setup](#local-setup)
- [Running the Project](#running-the-project)
- [Dataset Analysis](#dataset-analysis)
- [Configuration and Tooling](#configuration-and-tooling)
- [Planned Components](#planned-components)
- [Development Guidelines](#development-guidelines)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

Visa application outcome prediction is a binary classification problem. Given an applicant or employer profile, the model predicts whether a visa case will be **Certified** or **Denied**.

This repository is designed to demonstrate a complete ML workflow:

1. Ingest data from a source or database.
2. Validate the dataset against an expected schema.
3. Clean, encode, and scale the features.
4. Train and compare classification models.
5. Evaluate model performance.
6. Select and persist the best model.
7. Serve predictions through a web or API interface.
8. Package the application with Docker.
9. Track models and experiments with MLflow.
10. Track data and pipeline stages with DVC.
11. Automate validation and deployment through GitHub Actions.

## Dataset

The included dataset is located at:

```text
notebooks/Visadataset.csv
```

It contains 25,480 rows and 12 columns.

| Column | Description |
|---|---|
| `case_id` | Unique identifier for the visa application case |
| `continent` | Applicant's continent of origin |
| `education_of_employee` | Education level of the applicant |
| `has_job_experience` | Whether the applicant has prior job experience |
| `requires_job_training` | Whether the applicant requires job training |
| `no_of_employees` | Number of employees in the employer organization |
| `yr_of_estab` | Year the employer organization was established |
| `region_of_employment` | US region where employment is proposed |
| `prevailing_wage` | Prevailing wage for the occupation |
| `unit_of_wage` | Wage unit, such as Hour, Week, Month, or Year |
| `full_time_position` | Whether the position is full-time |
| `case_status` | Target variable: `Certified` or `Denied` |

The data is the EasyVisa dataset originally published on Kaggle. For the exact data source, terms, and licensing information, refer to the [Kaggle dataset page](https://www.kaggle.com/datasets/moro23/easyvisa-dataset).

## Repository Structure

```text
.
├── .github/workflows/       # GitHub Actions CI/CD workflow
├── config/                  # Project, model, and schema configuration
├── data/
│   ├── raw/                 # Raw ingested data
│   └── processed/           # Transformed training data
├── notebooks/
│   ├── Visadataset.csv      # EasyVisa dataset
│   ├── eda.ipynb            # Exploratory data analysis
│   └── trials.ipynb         # Experimental notebook
├── visa_prediction/
│   ├── components/          # Data, transformation, training, and pusher stages
│   ├── configuration/       # Runtime configuration loading
│   ├── constants/           # Shared project constants
│   ├── entity/              # Configuration and artifact dataclasses/entities
│   ├── exception/           # Custom exception handling
│   ├── logger/              # Logging configuration
│   ├── pipeline/            # Training and prediction pipelines
│   └── utils/               # Shared utility functions
├── app.py                   # Planned web/API application entry point
├── demo.py                  # Planned demonstration entry point
├── main.py                  # Planned training pipeline entry point
├── template.py              # Creates the intended project scaffold
├── dvc.yaml                 # Planned DVC pipeline definition
├── params.yaml              # Planned MLflow parameters
├── Dockerfile               # Planned container image definition
├── requirements.txt         # Python dependencies
└── setup.py                 # Python package setup
```

## ML Pipeline Design

The intended modular implementation follows this workflow:

1. **Constants** define reusable paths, keys, and project-wide settings.
2. **Configuration entities** define the inputs and outputs for each stage.
3. **Artifact entities** represent artifacts created during pipeline execution.
4. **Data ingestion** loads data from MongoDB or a local data source.
5. **Data validation** checks schema, columns, data types, and data quality.
6. **Data transformation** handles encoding, scaling, feature engineering, and train-test splitting.
7. **Model training** trains candidate classifiers and records parameters.
8. **Model evaluation** compares model metrics and identifies the best model.
9. **Model pusher** stores the selected model for local or cloud serving.
10. **Training pipeline** connects all stages and executes them in order.
11. **Prediction pipeline** validates input data and returns the model result.
12. **Application entry point** exposes prediction functionality to users.

## Prerequisites

The following tools are useful for the planned environment:

- [Git](https://git-scm.com/)
- [Python 3.11](https://www.python.org/)
- [Visual Studio Code](https://code.visualstudio.com/) or another Python IDE
- [Anaconda](https://www.anaconda.com/) or `venv`
- [Docker](https://www.docker.com/) for containerized deployment
- [MongoDB Atlas](https://www.mongodb.com/atlas) if database ingestion is enabled
- [DVC](https://dvc.org/) for data and pipeline versioning
- [MLflow](https://mlflow.org/) for experiment and model tracking

## Local Setup

Clone the repository:

```bash
git clone https://github.com/alhasanmolla/End-to-End-Machine-Learning-Project-Implementation.git
cd End-to-End-Machine-Learning-Project-Implementation
```

Create and activate a Python environment:

```bash
conda create -n visa_prediction python=3.11 -y
conda activate visa_prediction
```

Alternatively, use `venv`:

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

> `requirements.txt` is currently empty. Add and install project dependencies before running the implementation.

## Running the Project

The repository does not yet contain an executable ML training or serving implementation. The planned commands are:

```bash
# Training
python main.py

# Demonstration or web application
python demo.py

# Planned application entry point
python app.py
```

These entry points are currently empty placeholders. The first implementation step is to populate the pipeline modules and dependency files.

## Dataset Analysis

To open the included analysis notebooks:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn plotly
jupyter notebook notebooks/
```

Available notebooks:

- `notebooks/eda.ipynb` - exploratory data analysis and initial plotting.
- `notebooks/trials.ipynb` - experimentation and notebook setup.

Example one-line dataset check:

```bash
python -c "import csv; r=list(csv.reader(open('notebooks/Visadataset.csv', newline='', encoding='utf-8'))); print(f'Rows: {len(r)-1}, Columns: {len(r[0])}')"
```

## Configuration and Tooling

The repository includes placeholders for:

- `config/config.yaml` - artifact and component paths.
- `config/schema.yaml` - input schema and validation rules.
- `config/model.yaml` - model and hyperparameter configuration.
- `params.yaml` - experiment parameters.
- `dvc.yaml` - reproducible DVC pipeline stages.
- `Dockerfile` - application container definition.
- `.github/workflows/ci-cd.yml` - build, test, and deployment automation.
- `.dvc/config` - DVC remote and repository configuration.

These files are currently empty and must be configured when implementation begins.

## Planned Components

| Module | Intended responsibility |
|---|---|
| `components/data_ingestion.py` | Load or download raw data |
| `components/data_validation.py` | Check data quality and schema |
| `components/data_transformation.py` | Preprocess, encode, scale, and split data |
| `components/model_trainer.py` | Train candidate classifiers |
| `components/model_evaluation.py` | Calculate metrics and select a model |
| `components/model_pusher.py` | Save or deploy the selected model |
| `pipeline/training_pipeline.py` | Run the complete training workflow |
| `pipeline/prediction_pipeline.py` | Run inference for new input |
| `utils/main_utils.py` | Shared YAML, serialization, and utility operations |
| `exception/` | Capture descriptive, stack-aware exceptions |
| `logger/` | Standardize application logging |

## Development Guidelines

- Use one environment per project and avoid committing virtual environments.
- Keep raw data immutable; write derived data only to `data/processed/`.
- Add schema checks before transformation.
- Avoid training or inference code inside the web application entry point.
- Keep configuration separate from implementation.
- Record random seeds for reproducible experiments.
- Track experiment parameters and metrics.
- Add tests for validation, preprocessing, training, and prediction behavior.
- Never commit database credentials, API keys, or model secrets.
- Store secrets through environment variables or the deployment platform's secret manager.

## Troubleshooting

### Dependencies cannot be found

Make sure the environment is activated and dependencies are installed:

```bash
python -m pip install -r requirements.txt
```

### Python is not 3.11

Create a fresh environment using Python 3.11:

```bash
conda create -n visa_prediction python=3.11 -y
```

### No executable pipeline is available

The package and entry-point files are currently placeholders. Implement the modules listed under [Planned Components](#planned-components) before running `main.py`, `demo.py`, or `app.py`.

### Notebook cannot find the CSV

Run the notebook from the repository root, or use a project-relative path:

```text
notebooks/Visadataset.csv
```

## Contributing

Contributions are welcome. A useful contribution workflow is:

1. Create a feature branch.
2. Implement one isolated component.
3. Add or update tests.
4. Run formatting and test commands locally.
5. Open a pull request with the purpose, implementation, and test evidence.

## License

This project is licensed under the [MIT License](LICENSE).
