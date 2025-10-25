
# Seafloor Depth Inversion using ABCNN

This project implements an Aboundance-Based Convolutional Neural Network (ABCNN) for seafloor depth inversion and reconstruction from gravity data. It includes tools for training, evaluation, and a series of experiments to test the model's performance and robustness.

## Project Overview

- **Model:** An Aboundance-Based Convolutional Neural Network (ABCNN) is used to predict seafloor bathymetry.
- **Input Data:** Gravity anomaly data (1' resolution, from Smith and Sandwell).
- **Label Data:** Shipborne bathymetry survey data (from NOAA), used as ground truth for seafloor depth.
- **Experiments:** The project includes standard reconstruction experiments and specific tests to evaluate the model's robustness to contaminated data.

## Project Structure

```
.
├── dataset/                  # Folder containing the gravity and bathymetry data
├── method/                  # Main package for the ABCNN model
│   └── abcnn/               # Package containing the model implementation
├── utils/                   # Utility functions and tools for data processing
├── experiment_1/            # Seafloor inversion experiment 1
├── experiment_2/            # Seafloor inversion experiment 2
├── experiment_3/            # Seafloor inversion experiment 3 & regional migration test
├── contaminate_experiment_1/ # Robustness test 1 with contaminated data
├── contaminate_experiment_2/ # Robustness test 2 with contaminated data
├── contaminate_experiment_3/ # Robustness test 3 with contaminated data
└── README.md
```

## Getting Started

### Prerequisites

*   **IDE:** It is recommended to open this project using [PyCharm](https://www.jetbrains.com/pycharm/).
*   **Python:** Ensure you have Python 3.7+ installed. The specific package requirements are listed in a `requirements.txt` file (to be created by you).

### Installation & Setup

1.  **Clone the repository** or download the project folder.
2.  **Open the project in PyCharm:**
    *   Launch PyCharm.
    *   Select `File` -> `Open...`.
    *   Navigate to and select the root folder of this project.
    *   PyCharm will recognize it as a project.
3.  **Set up a Python interpreter:**
    *   Go to `File` -> `Settings` -> `Project: CompleteLm` -> `Python Interpreter`.
    *   Configure a virtual environment and install the required packages.
4.  **Install Dependencies:**
    *   If a `requirements.txt` file is provided, install the packages using:
        ```bash
        pip install -r requirements.txt
        ```

## Running Experiments

The core experiments can be run directly from their respective directories.

### Main Reconstruction & Prediction Experiments

To perform seafloor inversion and regional migration:
1.  Navigate to the `experiment_1`, `experiment_2`, or `experiment_3` folder in your terminal or PyCharm.
2.  Run the main Python script for that experiment (e.g., `python main.py`). The exact script name may vary, so check inside each folder.

### Robustness (Contamination) Tests

To evaluate the model's robustness against noisy or contaminated data:
1.  Navigate to the `contaminate_experiment_1`, `contaminate_experiment_2`, or `contaminate_experiment_3` folder.
2.  Run the main Python script for that contamination test.

## Data Sources & Acknowledgments

We extend our gratitude to the following organizations and individuals for providing the essential data used in this research:

*   **Gravity Data:** [Smith and Sandwell](https://topex.ucsd.edu/WWW_html/mar_grav.html) for the global gravity anomaly data at 1-minute resolution.
*   **Bathymetry Labels:** The [National Oceanic and Atmospheric Administration (NOAA)](https://www.noaa.gov/) for the shipborne survey data used as labels for seafloor depth.

## License

*Please add your chosen license here (e.g., ABCNN 1.0).*

