# Privacy and Local AI

Animavyr is designed around a local-first workspace. Stories, assets, workflows, and outputs are stored primarily in the local workspace selected by the user.

## Third-Party Endpoint Confirmation

Animavyr does not include or host any AI model and does not review outputs. Before the first endpoint save, connection test, or model fetch for LM Studio or ComfyUI, the App asks you to confirm both the prohibited-use and model/workflow-license statements.

That versioned, timestamped receipt is stored locally on your device only; it is not transferred by settings import, and clearing App data requires confirmation again.

## Data Flow with LM Studio and ComfyUI

When LM Studio or ComfyUI features are used, Animavyr sends task data (such as prompts, story excerpts, reference assets, and workflow parameters) to the endpoint configured by the user (local or LAN). A custom workflow or custom node may still call an external service even when the configured ComfyUI server is local. Review imported workflows, nodes, models, and endpoint settings before using confidential material.

## Licensing and Updates

Online paid-license activation sends only the necessary license identifier, a randomly generated installation identifier (without hardware fingerprints or computer names), and verification data—never your stories or creative assets. Gumroad serves as merchant of record and license key issuer for licenses sold through its platform. App updates and installer downloads are served via GitHub.

See the full [Privacy Policy](../PRIVACY.md) (updated 2026-11-26) for the governing details.
