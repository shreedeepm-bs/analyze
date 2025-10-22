# Data Processing Pipeline with GitHub Actions

This repository provides a robust and automated data processing pipeline. It demonstrates best practices for data manipulation using Python with Pandas, code quality enforcement with Ruff, and continuous integration/deployment (CI/CD) using GitHub Actions.

## Project Structure

*   `execute.py`: The core Python script responsible for data cleaning, transformation, and aggregation.
*   `data.xlsx`: The original Excel data file.
*   `data.csv`: The converted CSV data file, used by `execute.py`.
*   `.github/workflows/ci.yml`: The GitHub Actions workflow definition for CI/CD.
*   `index.html`: A simple, responsive HTML page providing an overview of the project and pipeline.
*   `LICENSE`: The MIT License.

## Features

*   **Data Processing**: Efficient data handling and transformation using Python and Pandas.
*   **Error Correction**: `execute.py` has been fixed to resolve a non-trivial data manipulation error, ensuring compatibility and best practices with Pandas 2.3+ and Python 3.11+.
*   **Code Quality**: Automated linting with Ruff to maintain high code standards.
*   **Automated Conversion**: `data.xlsx` is converted to `data.csv` and committed to the repository.
*   **CI/CD**: GitHub Actions workflow automates testing, execution, and deployment.
*   **GitHub Pages Deployment**: `result.json`, the output of the data processing, is automatically published to GitHub Pages, making it easily accessible.

## Setup and Local Development

To set up the project locally, follow these steps:

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-username/your-repo-name.git
    cd your-repo-name
    ```

2.  **Create a virtual environment (recommended)**:
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows: `venv\Scripts\activate`
    ```

3.  **Install dependencies**:
    ```bash
    pip install pandas ruff openpyxl
    ```

4.  **Data Conversion (if needed locally)**:
    The `data.xlsx` file is automatically converted to `data.csv` and committed to the repository. If you update `data.xlsx` locally and need to regenerate `data.csv`, you can do so with Python:
    ```bash
    python -c "import pandas as pd; df = pd.read_excel('data.xlsx'); df.to_csv('data.csv', index=False)"
    ```

5.  **Run the data processing script**:
    ```bash
    python execute.py
    ```
    This will print the JSON output to your console. To save it to a file:
    ```bash
    python execute.py > result.json
    ```

6.  **Run Ruff linter**:
    ```bash
    ruff check .
    ```

## GitHub Actions Workflow (`.github/workflows/ci.yml`)

The CI/CD pipeline is configured to run on every push to the `main` branch and on pull requests.

The workflow performs the following steps:

1.  **Checkout repository**: Fetches the code.
2.  **Set up Python 3.11**: Configures the environment with Python 3.11.
3.  **Install dependencies**: Installs `pandas` and `ruff`.
4.  **Run Ruff Linter**: Checks the Python code for style and quality issues, reporting them in the CI log.
5.  **Execute Python script**: Runs `execute.py` and redirects its JSON output to `result.json`.
6.  **Upload result.json as artifact**: `result.json` is uploaded as a GitHub Pages artifact.
7.  **Deploy to GitHub Pages**: The artifact (containing `result.json`) is deployed to GitHub Pages.

### Accessing `result.json`

After a successful CI/CD run, `result.json` will be available via GitHub Pages at a URL similar to:

`https://your-username.github.io/your-repository-name/result.json`

## License

This project is licensed under the MIT License - see the `LICENSE` file for details.
