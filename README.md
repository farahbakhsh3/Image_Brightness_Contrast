# Image Brightness and Contrast

A small Python example that adjusts image contrast and brightness with NumPy and displays the results with Matplotlib.

## What it does

The script in `main.py`:

1. Loads `01.jpg` from the repository root using scikit-image.
2. Displays the original image.
3. Applies contrast adjustment around the 8-bit midpoint (127.5) with a factor of 1.5.
4. Applies brightness scaling with a factor of 1.5.
5. Displays each adjusted image in a separate Matplotlib window.

The two transformations are implemented by `change_contrast(image_array, factor)` and `change_brightness(image_array, factor)`.

## Requirements

- Python 3
- NumPy
- Matplotlib
- scikit-image

Install the dependencies with:

```bash
python -m pip install numpy matplotlib scikit-image
```

## Run

Place an image named `01.jpg` in the repository root, then run:

```bash
python main.py
```

Run the command from the repository root because the input path is relative to the current working directory. The script opens interactive Matplotlib windows; it does not save adjusted images to disk.

## Function behavior

- `change_contrast(image_array, factor)` adjusts values around 127.5 and clips the result to [0, 255]. It raises `ValueError` when the factor is not positive.
- `change_brightness(image_array, factor)` multiplies pixel values by the supplied factor and clips the result to [0, 255]. The function currently does not validate the factor.
- Both functions convert the result to `uint8`, so the example is intended for 8-bit image data.

## Project structure

- `main.py`: transformation functions and the demonstration workflow.
- `01.jpg`: sample input image.
- `images/`: screenshots used in the repository presentation.
- `LICENSE`: GNU General Public License v3.0.

## Limitations

- The input filename and demonstration factors are hard-coded in `main.py`.
- Importing `main.py` also executes the image-loading and display workflow; the functions are not yet separated from the script entry point.
- There is no automated test suite or dependency lock file.
- Output images are displayed but not persisted.

## License

This project is distributed under the GNU GPL v3. See [LICENSE](LICENSE).
