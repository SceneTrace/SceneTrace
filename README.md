# SceneTrace - Video Search and Indexing

## Overview
This project is a comprehensive solution for searching and indexing video content. It allows users to quickly find relevant videos and the exact timestamp within those videos, based on a short query video snippet.

The system works by pre-processing a database of videos to extract various visual and audio features, which are then used to generate a digital signature for each video. When a user provides a query video, the system analyzes it, creates a sub-signature, and matches it against the pre-computed signatures to find the best match.

The output of the system is an interactive media player that displays the matched video, starting at the frame corresponding to the query video.

![SceneTrace player opened at the matching moment](docs/images/player.png)

*The player after a search. SceneTrace found the right video and opened it at the frame where the query clip begins.*

## Example

The query was a six-second clip cut from 00:14 of a video, shrunk to a quarter of the picture area, with noise added to both picture and sound. Four videos were indexed.

![Noisy query frame next to the same moment in the indexed video](docs/images/query_vs_match.png)

| | Result |
|---|---|
| Matched video | `big_buck_bunny.mp4` (correct) |
| Detected start frame | 421, which is 00:14 at 30 fps (correct) |
| Search time | About 3 seconds |

This is a single example, not a benchmark.

## How it works

1. **Index.** One frame per second of each video becomes a vector of brightness patterns (DCT), dominant colors and color variance. Each 1/30 second of sound becomes a vector of MFCC and frequency (FFT) features. Both are stored in PostgreSQL with pgvector.
2. **Find the video.** Each query frame is matched to its nearest stored frame by cosine distance, and the video with the most matches wins.
3. **Find the moment.** The query's sound is matched against that video only. Each match votes for a start frame, and the most common answer is used.
4. **Play it.** The player opens the video at that point.

## Key Features
- **Robust Video Indexing**: The system uses a combination of shot boundaries, color, motion, and sound features to create a unique digital signature for each video in the database.
- **Efficient Matching**: A vector database is used to store the pre-computed video signatures, allowing for fast and accurate matching of the query video sub-signature.
- **Interactive Media Player**: The final output is presented in a custom media player that allows users to play, pause, and reset the video, ensuring seamless playback of the matched content.
- **Extensible Architecture**: The modular design of the system makes it easy to incorporate additional feature extraction techniques or switch to different vector database solutions in the future.

## Architecture
The project is structured into the following modules:

- `preprocessing/`: Handles the extraction of visual and audio features from the video database and the generation of digital signatures.
- `matching/`: Responsible for managing the vector database, performing the sub-signature matching, and identifying the best match.
- `db/`: Stores and searches the video and audio vectors in PostgreSQL with pgvector.
- `gui/`: Implements the file selection window and the custom media player for displaying the output.
- `utils/`: Provides utility functions and helper classes used across the project.

## Dependencies

- `brew reinstall ffmpeg`
- `pip install -r requirements.txt`
- [VLC](https://www.videolan.org/vlc/), used by the player
- Docker, for the PostgreSQL database with pgvector

## Usage

Start the database from the repository root:

```bash
docker compose up -d postgres
```

Any PostgreSQL server with the pgvector extension also works, if it runs on port 5432 with `postgres` as the database, user and password.

Put the videos to index in `src/db/OriginalVideos/` as `.mp4` files (352×288, 30 fps). Then index them:

```bash
cd src
export PYTHONPATH=..
python main.py --action extract --store db/OriginalVideos
```

Open the app to search:

```bash
python main.py --player
```

Choose the query video (`.mp4`, 176×144) and its sound (`.wav`), then press **Load**.

![Query selection window](docs/images/query_selection.png)

## License
This project is licensed under the [MIT License](LICENSE).

The example images use *Big Buck Bunny*, © 2008 Blender Foundation, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), [peach.blender.org](https://peach.blender.org).
