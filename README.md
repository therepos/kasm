## Usage

Desktop apps built as Kasm images, opened in a browser from the Docker VM.

## Structure

```
kasm
├── .github
│   └── workflows
│       └── ci-upscayl.yml
└── upscayl
    ├── Dockerfile
    └── docker-compose.yml
```

- **ci-upscayl.yml** - builds the image on every change to `upscayl` and pushes it to `ghcr.io/therepos/kasm/upscayl`.
- **upscayl** - the image upscaler; needs an NVIDIA GPU with its driver and the NVIDIA Container Toolkit.
  - **Dockerfile** - takes the newest Upscayl at build time, so a rebuild is the update.
  - **docker-compose.yml** - the Portainer stack: `https://<host-ip>:3412`, user `kasm_user`, password from `VNC_PW`.

## Upscayl

- **Password** - set `VNC_PW` in the stack; left empty it is `password`.
- **Files** - the Downloads folder inside is `/mnt/sec/media/shared` on the VM; anything saved elsewhere goes when the stack is updated.

## Resources

- [Upscayl](https://upscayl.org/)
