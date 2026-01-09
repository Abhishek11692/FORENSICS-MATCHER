# AI Forensic Matcher v3 - Enhanced

An advanced forensic matching system for shoeprints and fingerprints using machine learning and computer vision.

## Features

- **Dual Mode Matching**: Shoeprint and Fingerprint matching capabilities
- **ORB-based Feature Matching**: Efficient feature detection and matching algorithm
- **Homography Transformation**: Accurate spatial alignment of images
- **Deep Learning Hybrid Approach**: Combines traditional and deep learning methods
- **PDF Report Generation**: Automated report generation with match results
- **Local Evidence Database**: SQLite-based evidence management system
- **Web Interface**: Streamlit-powered user-friendly interface
- **Sample Dataset**: Synthetic dataset (8+ shoeprints, 8+ fingerprints with variants)

## Project Structure

```
forensic_matcher_v3/
├── app.py                 # Main Streamlit application
├── utils.py              # Utility functions (ORB matching, homography)
├── deep_model.py         # Deep learning model and scoring
├── report.py             # PDF report generation
├── db.py                 # SQLite database management
├── requirements.txt      # Python dependencies
├── README.md             # This file
└── dataset/
    ├── fingerprints/     # Fingerprint sample images
    ├── shoeprints/       # Shoeprint sample images
    └── sample_queries/   # Test query images
```

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Setup Steps

1. **Create a virtual environment:**
   ```bash
   python -m venv venv
   ```

2. **Activate the virtual environment:**
   - On Windows:
     ```bash
     .\venv\Scripts\activate
     ```
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the Streamlit application:

```bash
streamlit run app.py
```

The app will open in your browser at `http://localhost:8501`

### How to Use

1. **Select Mode**: Choose between "Shoeprint Matching" or "Fingerprint Matching"
2. **Upload Image**: Upload a query image or select from sample test cases
3. **Adjust Sensitivity**: Use the slider to control the deep model's influence (0-1)
4. **View Results**: See matching scores and confidence levels
5. **Generate Report**: Create a PDF report of the match results
6. **Store Evidence**: Save results to the local SQLite database

## Dependencies

- **streamlit**: Web application framework
- **opencv-python**: Computer vision library
- **numpy**: Numerical computing
- **fpdf**: PDF generation
- **sqlalchemy**: Database ORM
- **python-dotenv**: Environment variable management
- **playsound**: Audio notification support

## Technical Details

### Matching Algorithm
- Uses ORB (Oriented FAST and Rotated BRIEF) for feature detection
- Applies homography transformation for image alignment
- Combines multiple scoring methods for robust matching

### Deep Learning Component
- Serves as a hybrid approach alongside traditional matching
- Customizable sensitivity parameter (0-1 scale)
- Proxy model implementation ready for trained models

### Database
- Local SQLite database for evidence storage
- Evidence tracking with timestamps
- Query history and results archival

## Notes

- **Synthetic Dataset**: The current dataset is synthetic and meant for testing/demo purposes
- **Production Use**: For real-world deployment, replace with authentic forensic images
- **Model Training**: The deep_model.py includes a fallback ORB-based proxy. You can integrate trained deep learning models in a `models/` directory when available
- **Sensitivity Tuning**: Adjust the hybrid weight slider based on your use case requirements

## Contributing

Contributions are welcome! Please feel free to submit pull requests or open issues for bugs and feature requests.

## License

This project is available under the MIT License. See LICENSE file for details.

## Author

Developed as an enhanced forensic matching solution with integrated machine learning capabilities.

## Disclaimer

This tool is for forensic analysis and research purposes. Ensure compliance with local laws and regulations when using this software for forensic investigations.
