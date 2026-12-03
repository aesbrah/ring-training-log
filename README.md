# Ring Training Log

Ring Training Log is a single-user project that brings the owner's Oura Ring data into a private streetlifting training log. The owner is its only user, and there is no public sign-up. This repository hosts the public project description and policies; the application code is private.

It has two parts:

- **Local viewer.** A read-only viewer on the owner's computer that shows recent sleep, heart rate variability, lowest overnight heart rate and Readiness Score.
- **Coaching-round service.** A small hosted service that runs when the owner opens a new coaching round in the owner's private Notion workspace. It reads the owner's Oura data for the days since the previous round and adds a text summary to that round's page, so the owner's training records include the owner's recovery data.

Ring Training Log is independent of Oura and is not endorsed by Oura.

[Privacy policy](PRIVACY.md) · [Terms of service](TERMS.md)
