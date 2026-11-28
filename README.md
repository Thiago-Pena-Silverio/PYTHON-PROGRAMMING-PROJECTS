# PYTHON-PROGRAMMING-PROJECTS

Two notebooks by Thiago Pena Silverio for the Python Programming module of the Higher Diploma in Data Analytics. The first explores how Python handles user input. The second uses dictionaries, a playlist class and pandas to work with music streaming data.

📁 **Projects**

| Notebook | What to try |
| --- | --- |
| [Python Fundamentals](Notebooks/Python_Fundamentals.ipynb) | Check a simple email pattern, generate a multiplication table, collect integers while handling invalid input, and calculate the mean and maximum of a mixed list of temperatures. |
| [SoundWave Music Library](Notebooks/SoundWave_Music_Library.ipynb) | Find the most-played song in a dictionary, merge two playlists, filter streamed tracks, total streams by genre and calculate average track duration by artist. |

🎵 **SoundWave data**

The [course CSV](Data/soundwave_streams.csv) contains 18 tracks by six artists across five genres. Pop accounts for 50.42 million streams in this sample. Six Pop tracks run for less than four minutes.

🛠️ **Tech Stack**

Python 3, Jupyter and pandas.

🖥️ **How to Run**

From the repository root:

```sh
python -m pip install jupyterlab pandas
python -m jupyterlab Notebooks
```

Open either notebook and choose **Run All Cells**. Python Fundamentals prompts for an email, a table size and five integer entries. SoundWave reads the CSV from the neighbouring Data folder. Both notebooks include example outputs for browsing on GitHub.
