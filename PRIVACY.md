# SuperFast Download Manager privacy policy

Effective 25 December 2026 · SFDM Chrome extension and desktop companion 1.5.0 · Afzaal565

## Browser activity

SFDM checks HTTP and HTTPS pages, links, images, media elements and network response metadata to find files and display download options. This can include page and resource URLs, redirects, filenames, media manifests, content types and sizes. It handles interactions with download controls and observes Chrome download events. Recent detections are kept temporarily in browser session storage. Automatic interception is off by default.

## Profile identification and sessions

Chrome stores preferences, exclusions and a random installation identifier locally. For signed-in profiles SFDM uses the Chrome account ID to compute a profile-specific SHA-256 digest. The extension sends the digest and installation identifier to the local companion through Native Messaging, without sending the raw account ID or email address. The companion compares digests with local Chrome account records. The desktop queue is shared across profiles using the same OS account.

For supported authenticated media requests, the local media tool may read cookies from a matched or explicitly selected Chrome profile and use applicable cookies with the source website. This can give the tool access to signed-in sessions. Only use profiles you control.

## Where information goes

For inspection, selected downloads and enabled interception, SFDM passes relevant URLs, format choices and metadata to the local desktop app. The app and its tools contact source sites, redirects and delivery networks, which receive your IP address, requested URLs and applicable request information. URLs can contain private access tokens. Tool installation or updates may contact GitHub. GitHub hosts releases and public support discussions under its own [privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

SFDM has no developer-operated analytics or advertising service. The software does not sell user data or use it for advertising or credit decisions. Google user data is used only for the user-facing browser integration.

## Retention and controls

Disable integration or exclude sites in the popup. Close tabs to clear their temporary detections. Removing the extension clears its local settings. Desktop history, URLs, file paths, profile associations, preferences and diagnostic logs may remain locally in plain text. Clear completed jobs in SFDM to remove completed entries. For a full local reset on Ubuntu, close SFDM and remove the swiftget data folder under XDG_DATA_HOME (normally ~/.local/share/swiftget) after backing up needed data. This erases queue and settings. Downloaded files and partial transfers in destination folders are separate. Clear website sessions through Chrome.

## Contact

Contact [Afzaal565 through SFDM support](https://github.com/Afzaal565/SFDM-Releases/issues) for general questions or deletion guidance. Issues are public. Never include private data or tokens. Policy updates will appear here with a revised effective date.
