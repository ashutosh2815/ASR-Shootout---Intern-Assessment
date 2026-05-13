# Vahan AI - ASR Model Evaluation

A comprehensive evaluation framework for comparing multiple Automatic Speech Recognition (ASR) models on Bangalore locality-based audio transcription.

## Project Overview

This project evaluates and compares the performance of various ASR APIs and models on transcribing location-specific audio samples from Bangalore neighborhoods. The evaluation uses metrics like Word Error Rate (WER), Character Error Rate (CER), and Locality Recognition Accuracy.

## Workspace Structure

```
Vahan AI/
├── README.md                          # This file
├── Audio/                             # Audio samples from Bangalore localities
│   ├── Bangalore.mpeg
│   ├── Bellandur.mpeg
│   ├── Bommanahalli.mpeg
│   ├── BTM_Layout.mpeg
│   ├── Electronic_city.mpeg
│   ├── HSR_Layout.mpeg
│   ├── HSR.mpeg
│   ├── Indiranagar.mpeg
│   ├── Jaynagar.mpeg
│   ├── Kormangala.mpeg
│   ├── KRPuram_Railway_Station.mpeg
│   ├── Majestic_Bus_Stand.mpeg
│   ├── Marathahalli.mpeg
│   ├── Peenya.mpeg
│   ├── RajajiNagar.mpeg
│   ├── Sarjapur.mpeg
│   ├── Silk_Board_Junction.mpeg
│   ├── Whitefield.mpeg
│   ├── Yelahanka.mpeg
│   └── Yelahanka2.mpeg
├── ASR Notebooks/
│   ├── asr_Assembly_AI.ipynb          # Assembly AI transcription
│   ├── asr_Cohere_Transcribe_AI.ipynb # Cohere Transcribe AI transcription
│   ├── asr_Deepgram.ipynb             # Deepgram transcription
│   ├── asr_Sarvam_AI.ipynb            # Sarvam AI transcription
│   └── asr_Wishper_AI.ipynb           # OpenAI Whisper transcription
└── metric.ipynb                        # Evaluation and comparison metrics
```

## ASR Models Evaluated

1. **Deepgram** - Advanced speech recognition API
2. **OpenAI Whisper** - Open-source speech recognition model
3. **Sarvam AI** - Indian language-focused ASR
4. **Assembly AI** - Comprehensive speech AI platform
5. **Cohere Transcribe AI** - Cohere's transcription service

## Evaluation Metrics

### 1. **Word Error Rate (WER)**
Measures the percentage of words transcribed incorrectly compared to the ground truth.
- Lower WER = Better performance
- Formula: (Substitutions + Deletions + Insertions) / Total Words

### 2. **Character Error Rate (CER)**
Measures the percentage of characters transcribed incorrectly.
- Lower CER = Better performance
- Formula: (Char Substitutions + Deletions + Insertions) / Total Characters

### 3. **Locality Recognition Accuracy**
Measures how accurately each model identifies Bangalore localities mentioned in audio.
- Higher accuracy = Better locality recognition
- Binary classification (correctly identified or not)

## Usage

### Running Individual ASR Notebooks

Each ASR notebook handles transcription for a specific service:

1. Open the desired ASR notebook (e.g., `asr_Deepgram.ipynb`)
2. Provide API credentials if required
3. Run the cells to transcribe audio samples
4. Results are saved to `Result_Updated.xlsx`

### Running Metrics Evaluation

1. Ensure `Result_Updated.xlsx` exists with transcription results from all ASR services
2. Open `metric.ipynb`
3. Run all cells sequentially
4. Generated outputs:
   - `Final_ASR_Evaluation.xlsx` - Complete evaluation with WER, CER, and locality metrics
   - `Failure_Analysis.xlsx` - Analysis of high-error transcriptions
   - `Locality_Recognition_Results.xlsx` - Locality accuracy comparison
   - `Overall_Accuracy_Results.xlsx` - Accuracy percentages
   - `Overall_Accuracy_Comparison_vs_Deepgram.xlsx` - Performance comparison against Deepgram baseline

## Dependencies

### Required Python Packages
```
pandas
jiwer
matplotlib
openpyxl
numpy
```

### Installation
```bash
pip install pandas jiwer matplotlib openpyxl numpy
```

## Key Features

- **Multi-model comparison**: Evaluate 5 different ASR services
- **Locality-specific evaluation**: Special focus on Bangalore neighborhood recognition
- **Multiple metrics**: WER, CER, and custom locality accuracy metrics
- **Comprehensive reporting**: Generates detailed Excel reports for analysis
- **Baseline comparison**: Performance metrics relative to Deepgram baseline
- **Failure analysis**: Identifies and analyzes high-error cases

## Output Files

| File | Description |
|------|-------------|
| `Final_ASR_Evaluation.xlsx` | Complete evaluation dataset with all metrics |
| `Locality_Recognition_Results.xlsx` | Locality accuracy comparison |
| `Overall_Accuracy_Results.xlsx` | Overall transcription accuracy by model |
| `Overall_Accuracy_Comparison_vs_Deepgram.xlsx` | Performance vs Deepgram baseline |
| `Failure_Analysis.xlsx` | High-error transcription cases |

## Supported Localities

The evaluation includes 30 Bangalore localities:
- Koramangala, Indiranagar, Whitefield, Electronic City, Marathahalli, Jayanagar, Rajajinagar, Hebbal, Yelahanka, Banashankari, HSR Layout, BTM Layout, Majestic, Silk Board, Bellandur, Sarjapur, Bommanahalli, KR Puram, Peenya, Yeshwanthpur, Byatarayanapura, Kadugondanahalli, Hesaraghatta, Chikkabanavara, Rajarajeshwarinagar, Kothanur Dinne, Thanisandra, Doddanekundi, Kengeri Upanagara, Thalaghattapura

## How to Extend

To add more ASR models:

1. Create a new notebook: `asr_[ModelName].ipynb`
2. Implement transcription logic for the new service
3. Save results in the same format as other notebooks
4. Update `metric.ipynb` to include the new model in evaluation
5. Add new metric columns following the naming convention

## Notes

- Ensure audio files are in `.mpeg` format
- API keys must be configured before running individual ASR notebooks
- Ground truth transcriptions should be in the `Actual_Input` column of the results file
- All results are saved as Excel files for easy analysis and sharing

## License

[Add your license information here]

## Contact

For questions or contributions, please reach out to the project maintainers.
