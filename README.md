# Issabel Call Center — Installation Reference

A legacy infrastructure learning repository containing an Issabel server reference document. Its scope is documenting a call center platform, not providing a maintained automated deployment.

## Repository contents

| Item | Description |
| --- | --- |
| [Issabel server.pdf](Issabel%20server.pdf) | Existing server setup reference |
| [Web scraping notebook](web_scrapping_https_www_worldometers_info_coronavirus_.ipynb) | Separate historical notebook retained in the original repository; unrelated to the Issabel setup |

## Infrastructure concepts

```mermaid
flowchart LR
    A[Call agents / endpoints] <--> B[Call center / PBX platform]
    B <--> C[Telephony provider or trunk]
    D[Administrator] --> B
```

This conceptual diagram indicates typical system boundaries, not an implementation verified in this repository.

## Before using this reference

- Check the document's software versions and applicability to the chosen platform.
- Use an isolated test environment. Review management access, network policy, credential handling and call routing before connecting real endpoints.
- Confirm any recording, privacy and retention requirements for the environment.
- Verify documentation attribution and redistribution rights.

**Status:** Historical documentation archive. No deployment, integration or call testing has been verified in this update.
