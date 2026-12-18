# VisionGuard · AI for Safer Driving

**TreeHacks · Tesla Grand Prize** · [Team and demo on Devpost](https://devpost.com/software/visionguard-smart-vision-for-smarter-driving)

VisionGuard is a hackathon prototype for answering questions about driving videos. We tested whether vision-language models could identify road conditions and driver behavior, and how often their answers changed when we shuffled the choices.

## Explore the project

- [Gemini](benchmark_gemini.ipynb) and [OpenAI](benchmark_openai.ipynb) notebooks show the model benchmarks. Running inference requires provider credentials and may incur charges.
- [Inference experiments](inference-techniques%20copy.ipynb) explore prompting strategies.
- [Voting script](combine.py) joins three saved prediction files by question ID. It picks the most frequent answer and breaks three-way ties in favor of the first file.

## Replay the vote locally

From a fresh checkout with Python and pandas installed, run `python combine.py`. This reads `o1_baseline.csv`, `o4_baseline.csv` and `gemini_pro_2.0.csv` and overwrites `majority_voted_results.csv`. No model calls are needed.

## Limits

We also tried GRPO fine-tuning on NuScenes-QA. GPU memory limited us to a batch size of one, and that run underperformed the API baselines. We did not validate the prototype for use in a vehicle.
