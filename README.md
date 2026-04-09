# Full Cycle Docker Go

A minimal Go application that prints "Full Cycle Rocks!!" optimized for Docker containers.

## Docker Hub

[Link to Docker Hub Repository](https://hub.docker.com/r/yourusername/fullcycle-docker-go)

## Usage

Run the application using Docker:

```bash
docker run yourusername/fullcycle-docker-go
```

Expected output:
```
Full Cycle Rocks!!
```

## Optimizations

This project employs advanced Docker image optimization techniques to achieve a final image size under 2MB:

- **Multi-stage build**: Separates build and runtime environments, excluding build dependencies from the final image.
- **Static binary**: Compiled with `CGO_ENABLED=0` to create a statically linked binary that doesn't require external libraries.
- **Optimization flags**: Uses `-ldflags="-s -w"` to strip debug information and symbol tables, reducing binary size.
- **Scratch base image**: The final image uses `scratch` (empty image) as the base, containing only the essential binary.
- **Automatic execution**: Configured with `ENTRYPOINT` for seamless container startup.

## Build Locally

To build the Docker image locally:

```bash
docker build -t fullcycle-docker-go .
```

## Requirements

- Docker
- Go 1.21 (for local development)