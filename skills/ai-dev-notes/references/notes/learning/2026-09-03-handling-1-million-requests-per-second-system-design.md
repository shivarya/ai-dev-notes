---
title: Scaling one API to 1 million requests per second (system design video)
summary: A reel recommending a YouTube video that scales a single API step by step, with SQL, Redis, Node.js clustering and real EC2 load tests, to 1 million requests per second; the video link is in the comments.
tags: [system-design, scaling, redis, nodejs, ec2, backend, home-idea-collection]
source_url: https://www.instagram.com/reel/Dc00h4jTHnQ/
author: "@wdf_ai"
posted: 2026-09-03
language: hi
use_when: studying system design or backend scaling; preparing for system design interviews; optimising a slow Node.js API or planning caching and clustering
accuracy: verified
reviewed: 2026-11-27
---


## Key points
- The video starts from one API and adds optimisations step by step: SQL, Redis caching and clustering are named in the reel; the caption adds Node.js clustering and a C++ stage.
- It is hands-on: code is deployed to multiple EC2 instances and tested for real. A screen in the reel is captioned "Step by Step Setup & Test" and shows an EC2 instances list.
- Context claim: companies such as Netflix, Uber and AWS work at larger scale, and a small mistake can add a large cloud bill (the caption says past $10,000; the spoken line mentions about $1,000; the reel is inconsistent).
- The shown video is titled "Let's Handle 1 Million Requests per Second" from the channel Cododev, dated Feb 6, 2026.

## Details
**Tools & links mentioned**
- Video: https://www.youtube.com/watch?v=W4EwfEU8CGA (link posted by two commenters)
- Redis, SQL, Node.js clustering, AWS EC2
- A commenter also suggests syssimulator.com as a system-design learning site (not checked)

**How to apply**
Watch the video, then reproduce the sequence on a small test API: baseline, add a cache, add clustering, then scale out across instances and measure each step.

## Filled in from research
- The link given by commenters resolves to a YouTube video titled "Let's Handle 1 Million Requests per Second, It's Scarier Than You Think!" ([youtu.be/W4EwfEU8CGA](https://youtu.be/W4EwfEU8CGA)). The page fetch returned only the title; the channel name (Cododev), view count and date come from the reel's own screen capture, and the source-code links in the description were not readable.
