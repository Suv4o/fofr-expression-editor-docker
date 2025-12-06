# Expression Editor Docker Setup

This project sets up the [fofr/expression-editor](https://replicate.com/fofr/expression-editor) model to run locally via Docker.

## Prerequisites

-   Docker with NVIDIA GPU support (nvidia-docker)
-   NVIDIA GPU with CUDA support
-   [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) VS Code extension

## Quick Start

### Option 1: Using Docker Compose (Recommended)

```bash
docker-compose up -d
```

### Option 2: Using Docker directly

```bash
docker run -d -p 5000:5000 --gpus=all r8.im/fofr/expression-editor@sha256:bf913bc90e1c44ba288ba3942a538693b72e8cc7df576f3beebe56adc0a92b86
```

## Using the API

1. Install the [REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client) extension in VS Code
2. Open `api.http` file
3. Click "Send Request" above any request to execute it

## API Parameters

| Parameter        | Description         | Range                |
| ---------------- | ------------------- | -------------------- |
| `image`          | Input image URL     | URL string           |
| `smile`          | Smile intensity     | -1 to 1              |
| `wink`           | Wink intensity      | 0 to 1               |
| `blink`          | Blink intensity     | 0 to 1               |
| `eyebrow`        | Eyebrow raise       | -1 to 1              |
| `aaa`            | Mouth open "AAA"    | 0 to 1               |
| `eee`            | Mouth "EEE"         | 0 to 1               |
| `woo`            | Mouth "WOO"         | 0 to 1               |
| `pupil_x`        | Pupil X position    | -15 to 15            |
| `pupil_y`        | Pupil Y position    | -15 to 15            |
| `rotate_pitch`   | Head pitch rotation | -20 to 20            |
| `rotate_yaw`     | Head yaw rotation   | -20 to 20            |
| `rotate_roll`    | Head roll rotation  | -20 to 20            |
| `crop_factor`    | Crop factor         | 1.5 to 2.5           |
| `src_ratio`      | Source ratio        | 0 to 1               |
| `sample_ratio`   | Sample ratio        | 0 to 1               |
| `output_format`  | Output format       | "webp", "png", "jpg" |
| `output_quality` | Output quality      | 1 to 100             |

## Stopping the Container

```bash
docker-compose down
```

Or if using Docker directly:

```bash
docker stop $(docker ps -q --filter ancestor=r8.im/fofr/expression-editor@sha256:bf913bc90e1c44ba288ba3942a538693b72e8cc7df576f3beebe56adc0a92b86)
```
