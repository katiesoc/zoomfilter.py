# zoomfilter.py

A Python video filter that combines an Instagram-inspired dark aesthetic with a zoom-blur effect.

## About

`zoomfilter.py` recreates the look of Instagram's dark aesthetic and zoom blur filters in a standalone, open-source script. It was made to provide a dependable alternative when Instagram hides or removes these filters without warning.

## Requirements

- Python 3
- OpenCV for Python (`python3-opencv`)
- NumPy (`python3-numpy`)
- FFmpeg

On Debian- or Ubuntu-based systems, install the dependencies with:

```bash
sudo apt install python3-opencv python3-numpy ffmpeg
```

## Usage

Run the script from a terminal, passing the input and output video paths:

```bash
python3 zoomfilter.py [input_file].mp4 [output_file].mp4
```

For example:

```bash
python3 zoomfilter.py input.mp4 output.mp4
```

The script reads `input.mp4` and writes the processed video to `output.mp4`.

## Notes

- Replace the example filenames with the paths to your own video files.
- Make sure the input video is accessible from the directory where you run the command, or provide its full path.
