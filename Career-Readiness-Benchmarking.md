# Process: Career Readiness Benchmarking

**Authors**: James

## Overview
Gradpace provides a user with their readiness score through the use of occupation-specifc benchmarks that represent the optimal candidate for the role. By comparing the user's profile information against the skills and experience demanded by the workforce, Gradpace will provide a readiness score out of 100 that can be used to easily identify where the user may have skill gaps. 

Your score appears in the **Career readiness** card in the [[Student Profile|Student-Profile]].

In the current prototype, users are benchmarked against **Software Developer** roles.

## How the process works
1. In profile setup you choose your target role and upload information about your coursework and skills. See [[Task: Adding Skills and Proficiency Levels|Adding-Skills-and-Proficiency-Levels]].
2. Our algorithms reference the information you provided against the benchmark for the role chosen during sign-up.
3. Your score is generated and displayed in the career readiness dashboard.
4. As events and career development opportunities approach, Gradpace will suggest certain events to improve your readiness score.

## How readiness score is calculated
The readiness score (out of 100) shows how well a user's skills match what employers want for their target role, which is the benchmark. GradPace makes this benchmark by checking job postings for many roles and weights each skill by how often it's listed in job postings, so in-demand skills count for more. Each skill the student has earns part of its weight based on their proficiency level: Beginner (25%), Intermediate (50%), Advanced (75%), or Expert (100%). A skill with no level counts as Beginner. The score is the points earned out of the points possible. The score places the student in a band: Career ready (85–100), Building momentum (60–84), Getting started (30–59), or Just beginning (0–29).

In the current prototype, skills and a target role can only be added through the API (`POST /api/auth/profile/skills/`). The score is calculated with `GET /api/benchmark/me/`, which also returns the student's skill gaps and the skills with the most room to grow. Until a score is calculated, the Career readiness card shows "Not calculated."