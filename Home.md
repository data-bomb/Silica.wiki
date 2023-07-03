![Silica Logo](https://silicagame.com/_next/static/media/silica_logo.37ea77ee.svg)



Admin System

```mermaid
graph LR;
    A[!kick Mod]-->B[Admin Extension];
    C[!ban Mod]-->B[Admin Extension];
    D[!mute Mod]-->B[Admin Extension];
    G[Other Mods]-->B[Admin Extension];
    B[Admin Extension]-->E[Admin Mod];
    B-->A;
    B-->C;
    B-->D;
    B-->G;
    E-->B;
    E-- Extension Methods --> F[Silica Player Class]
```