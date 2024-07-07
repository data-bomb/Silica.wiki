![Silica Logo](https://silicagame.com/_next/static/media/silica_logo.37ea77ee.svg)



# Architecture

```mermaid
graph LR;
    A[!kick Mod]-->B[Admin Mod];
    C[!ban Mod]-->B[Admin Mod];
    D[!mute Mod]-->B[Admin Mod];
    G[Other Mods]-->B[Admin Mod]
    B[Admin Mod]-->F[Silica Player Class]
```