## Dockerfile FROM Instruction

    The FROM instruction specifies the base image from which Docker builds a new image.
    In simple words: FROM tells Docker where to start when building your custom image.

## Syntax
     FROM <image>:<tag>
     FROM ubuntu:24.04
     FROM nginx:latest

     - FROM – Dockerfile instruction.
     - ubuntu, nginx, node – Base image names.
     - 24.04, latest, 24 – Image tags (versions).

## Why do we need FROM ?
    Imagine you want to run a Node.js application.

## Your application requires:
    - Linux environment
    - Node.js runtime
    - npm package manager
    - Application code

Instead of installing everything from scratch, you can use an existing Node.js base image.