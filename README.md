# Fornax Community Events

This repository holds landing pages, slides, and other material for workshops and events that use the [Fornax Science Console](https://pcos.gsfc.nasa.gov/Fornax/), NASA's cloud-based platform for astronomy data analysis.
Each event has its own landing page with the agenda and links to slides and other materials.
Organizers and speakers update their own sessions directly through pull requests.

## Contact

Contact [Fornax Community Forum](https://discourse.fornax.sciencecloud.nasa.gov/) with questions or submit a bug report as an [issue in this repo](https://github.com/nasa-fornax/fornax-community-events/issues).

## Contributing

This repository is public.
All contributed content, including in branches and pull requests, is public from the moment it is pushed.

Each event has its own directory under `events/<year>/<event>/` (e.g., `events/2026/aas249-splinter/`).
An event's directory holds:

- `<event>.md`: the event's landing page.
  The URL will be `fornax-community-events/<event>`.
- If more structure is necessary, additional markdown files in the event's directory.
- Slides and any other files for the event.

To update your event:

1. [Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo) this repository (preferred way), or create a branch if you have write access.
2. Update your event's content.
    - Landing page: Most [MyST Markdown](https://mystmd.org/guide) is supported.
      For example, [Definition Lists](https://mystmd.org/guide/typography#definition-lists), [Admonitions](https://mystmd.org/guide/admonitions), and [Tables](https://mystmd.org/guide/tables) can help landing pages look nice.
    - Slides: We recommend PDF.
    - ~~Videos:~~ videos are too large for the repository.
      We recommend you post on YouTube and then [embed](https://mystmd.org/guide/figures#video-embed-youtube) on your landing page.
3. Open a pull request.
    - CI will build a "preview" of the site with your changes.
      To open it, go to the "Checks" section of the pull request and click the `--> Rendering Preview <--` link.
      Use it to check that your pages look right and your links work.