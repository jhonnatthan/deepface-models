# DeepFace weights (community mirror)

This repository hosts **weight files (`.h5`)** used by the [DeepFace](https://github.com/serengil/deepface) library for face detection and embeddings. Many workflows relied on official model URLs or repositories that are no longer available; these files were **saved locally** and are shared so the community can keep using the ecosystem without broken download links.

> **Disclaimer:** this is an **unofficial mirror** of artifacts. It does not replace DeepFace documentation or support. Respect the licenses of the original models (FaceNet, RetinaFace, etc.) in your use.

## What is included

| File | Description (typical DeepFace usage) |
|------|--------------------------------------|
| `facenet512_weights.h5` | FaceNet weights with 512-D embeddings (face recognition / verification). |
| `retinaface.h5` | RetinaFace detector weights (face localization in images). |

### Integrity (SHA-256)

Verify the files after download or clone:

```text
facenet512_weights.h5
  3f76b5117a9ca574d536af8199e6720089eb4ad3dc7e93534496d88265de864f

retinaface.h5
  ecb2393a89da3dd3d6796ad86660e298f62a0c8ae7578d92eb6af14e0bb93adf
```

On macOS/Linux:

```bash
shasum -a 256 facenet512_weights.h5 retinaface.h5
```

## Using with DeepFace

1. Install the library (e.g. `pip install deepface`).

2. Copy the `.h5` files into the DeepFace weights folder:

   - **Default:** `~/.deepface/weights/`
   - **Custom:** set `DEEPFACE_HOME` and place files under `$DEEPFACE_HOME/.deepface/weights/`

   Example:

   ```bash
   mkdir -p ~/.deepface/weights
   cp facenet512_weights.h5 retinaface.h5 ~/.deepface/weights/
   ```

3. In Python, if you use a custom home directory, set it **before** importing or loading models:

   ```python
   import os

   os.environ["DEEPFACE_HOME"] = "/path/to/your/deepface_home"
   ```

   Files should live under `/path/to/your/deepface_home/.deepface/weights/`.

4. Use DeepFace as usual (e.g. `model_name="Facenet512"`, `retinaface` detector per your installed version’s API).

If filenames match what your DeepFace version expects, the library will typically **use the local weights** instead of downloading again.

## Contributing

If you have other compatible weights (age, gender, emotion, ArcFace, etc.) and want to extend this mirror, open a PR or issue with **filenames**, **checksums**, and the **minimum DeepFace version** you tested.

## License and credits

- **Weights** belong to their respective research projects and implementations (FaceNet, RetinaFace, DeepFace packaging).
- This repository **does not claim** ownership of the models; it only **redistributes copies** for continuity and reproducibility.
- Review the [DeepFace](https://github.com/serengil/deepface) license and the original model publications before commercial use or further redistribution.

---

Star the repo if it saved you time—it helps others find the mirror.
