# Emotion Story Illustrator

A data-driven tool that finds which emotions are missing from children's stories, then generates illustrated, narrated story videos that focus on those emotions, using colour psychology to help children with learning differences recognise how a character feels.

![Emotional representation gap in children's stories](images/emotion_gap.png)
*How far each emotion is from a balanced share in 10,000 children's stories: joy is heavily overrepresented, and anger is the most underrepresented.*

<p align="center">
  <img src="examples/frame_0.png" width="22%" alt="Story frame 1">
  <img src="examples/frame_1.png" width="22%" alt="Story frame 2">
  <img src="examples/frame_2.png" width="22%" alt="Story frame 3">
  <img src="examples/frame_3.png" width="22%" alt="Story frame 4">
</p>
<p align="center"><em>Illustrated scenes generated for a story about anger.</em></p>

## Why this project matters

Children learn to understand their feelings partly through the stories they read, but those stories don't cover all emotions equally. Analysing 10,000 stories from the TinyStories dataset showed that **joy appears in 27.3%** of stories, almost double a balanced share, while **anger appears in only 5.7%**, making it the most underrepresented emotion. Anger is a normal part of growing up, and children who find it hard to manage, including many with ADHD, have very few stories that show it being handled in a healthy way. This project uses that finding to generate new stories for the emotions children see least, with pictures and narration so that children who can't yet read independently, or who struggle to pick up emotional cues from text, can still follow along.

## How it works

1. **Data analysis:** samples 10,000 stories from TinyStories (2.1 million short stories written for young children) and classifies the emotion of each one into one of seven categories.
2. **Gap analysis:** compares each emotion's share with a balanced distribution and charts which emotions are over- and underrepresented, how confident the classifier is, and how story length varies by emotion.
3. **Colour psychology system:** maps each emotion to a colour palette and visual style.
4. **Story generator:** takes a story, detects its emotion, generates an illustration for each scene in the matching style, adds spoken narration, and combines it all into a short video.

## Key findings

| Emotion | Share of stories | Compared with a balanced share (14.3%) |
|---|---|---|
| Joy | 27.3% | 13.0 points above |
| Fear | 18.9% | 4.6 points above |
| Surprise | 10.2% | 4.1 points below |
| Anger | 5.7% | 8.6 points below (most underrepresented) |

Anger stories were also the longest on average (226 words), suggesting that when authors do write about anger, they take time to develop and resolve it. Fear stories were among the shortest (172 words), suggesting fear is mostly used as a brief plot device rather than explored.

## Example output

The `examples/` folder holds a story generated about anger, the most underrepresented emotion:

- `anger_story.mp4`: the finished narrated video
- `frame_0.png` to `frame_3.png`: the illustrated scenes

## Tools used

- **Python** in **Google Colab** (T4 GPU)
- **Hugging Face Datasets:** TinyStories
- **Hugging Face Transformers:** `j-hartmann/emotion-english-distilroberta-base` for emotion classification
- **Diffusers:** Stable Diffusion v1.5 (`runwayml/stable-diffusion-v1-5`) for illustrations
- **gTTS:** text-to-speech narration
- **MoviePy:** assembling the video
- **pandas, NumPy, Matplotlib:** analysis and charts

## Data

The data is not stored in this repository. The notebook downloads it automatically:

- **TinyStories** (Eldan & Li, 2023, Microsoft Research): https://huggingface.co/datasets/roneneldan/TinyStories

The 10,000-story sample is drawn with a fixed random seed (42), so running the notebook again produces the same sample and results. The notebook saves the sample and the classification results as CSV files as it runs.

## How to run it

The easiest way is **Google Colab**, because the image generation needs a GPU:

1. Open `children_story_emotion_analysis.ipynb` in Google Colab.
2. Go to **Runtime → Change runtime type** and choose a **T4 GPU**.
3. Run the cells in order. Each stage installs the libraries it needs.

To run it locally instead, you need an NVIDIA GPU, then:

```
pip install -r requirements.txt
jupyter notebook children_story_emotion_analysis.ipynb
```

The cells that use `google.colab` (for downloading files) can be skipped when running locally.
